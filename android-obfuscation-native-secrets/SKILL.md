---
name: android-obfuscation-native-secrets
description: >-
  Port and implement two Android static/binary hardening layers from newsrintami-mobile-v5
  into any Android project: (1) Custom ProGuard/R8 homoglyph obfuscation dictionary, and
  (2) AES-128-CBC build-time secret generator compiled into a native JNI/C++ (.so) library
  with caller package name and release signing certificate SHA-256 verification.
  Use when hardening Android release builds against reverse engineering, APK repackaging,
  and plaintext secret extraction.
---

# Android Custom ProGuard Dictionary & AES-128 Build-Time Native Secrets

Implement two complementary static/binary security layers for Android (Kotlin + Gradle Kotlin DSL + CMake/NDK):

1. **Custom ProGuard / R8 Homoglyph Dictionary** — replaces default `a/b/c` obfuscated identifiers with visually confusing lookalike identifiers (`0`/`O`/`o`) to slow down decompilation and manual hooking.
2. **AES-128 Build-Time Secret Generator (JNI/NDK)** — reads secrets from a gitignored `.properties` file at build time, encrypts every secret with a fresh per-build random AES-128-CBC key & IV into an auto-generated C++ header (`gen_secrets.h`), and decrypts them inside a native `.so` library only after verifying caller `packageName` and release keystore SHA-256 certificate fingerprint.

---

## Prerequisites Check

Before making changes in the target Android project, inspect:
- `settings.gradle.kts` and `buildSrc/` or `build-logic/` (to see where Gradle helper classes live).
- `app/build.gradle.kts` (build types, product flavors, `signingConfigs`, `proguardFiles`, `externalNativeBuild`, NDK/CMake version).
- `.gitignore` (ensure secret property files, keystores, and `gen_secrets.h` are ignored).
- Existing ProGuard files (e.g. `app/proguard-rules.pro`) and existing native/JNI code if any.

---

## Part 1: Custom ProGuard / R8 Obfuscation Dictionary

### Step 1.1: Generate or Copy the Homoglyph Dictionary
Place `proguard-dictionary.txt` at the project root (or module root).
- Each line must be a unique valid Java/DEX identifier (e.g., 4,000–5,000 lines composed of homoglyphs such as `O`, `o`, `0` — note: the first character of a Java identifier cannot be a digit on some toolchains, or if using R8, verify build succeeds; safest is starting with `O`/`o`/`l`/`I` or reusing the tested `proguard-dictionary.txt` from `newsrintami-mobile-v5`).
- Never duplicate lines.

### Step 1.2: Wire Dictionary Directives in ProGuard Rules
In the app's release ProGuard file (e.g. `app/proguard-rules.pro`):

```proguard
# Custom homoglyph obfuscation dictionary (adjust relative path to project root)
-obfuscationdictionary "../proguard-dictionary.txt"
-classobfuscationdictionary "../proguard-dictionary.txt"
-packageobfuscationdictionary "../proguard-dictionary.txt"

# Preserve minimal stack-trace info for Crashlytics/retrace without leaking filenames
-keepattributes SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile

# Preserve annotations, generics, inner classes (Retrofit, Gson, Moshi, Coroutines)
-keepattributes *Annotation*,Signature,InnerClasses,EnclosingMethod

# Keep JNI bridge class & native methods so JNI symbol names stay valid
-keep class <your.package>.security.SecureKeys { *; }
```

### Step 1.3: Enable Minification in `app/build.gradle.kts`
Ensure release build types have:
```kotlin
buildTypes {
    release {
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(
            getDefaultProguardFile("proguard-android-optimize.txt"),
            "proguard-rules.pro"
        )
    }
}
```
> Do NOT enable `-overloadaggressively` if you rely on unambiguous Crashlytics/ACRA retrace stack traces.

---

## Part 2: AES-128 Build-Time Native Secret Generator

### Step 2.1: Gitignore Sensitive & Generated Files
Add these entries to `.gitignore`:
```gitignore
# Secret properties & keystores
secrets.properties
*.jks
*.keystore

# Auto-generated native secrets header
gen_secrets.h
**/gen_secrets.h
```
Create a template `secrets.properties.example` (committed) documenting required keys without real values.

### Step 2.2: Create Gradle Build-Time `SecretsGenerator.kt`
Place `SecretsGenerator.kt` inside `buildSrc/src/main/java/` (or your `build-logic` convention plugin):

1. Generate a **new random 16-byte AES-128 key and 16-byte IV** per build using `java.security.SecureRandom`.
2. Encrypt each secret with `Cipher.getInstance("AES/CBC/PKCS5Padding")` and format bytes as C++ hex literals (`0xab, 0xcd, ...`).
3. Extract the **official release signing certificate SHA-256 fingerprint** (`XX:XX:...` uppercase colon-separated) directly from the release keystore (`KeyStore.getInstance(KeyStore.getDefaultType())` -> `cert.encoded` -> `MessageDigest.getInstance("SHA-256")`), with fallback to `OFFICIAL_RELEASE_SIGNATURE` in the properties file if the keystore is absent on CI/dev machines.
4. Map each secret key name to its **unsigned 32-bit Java `String.hashCode()`** (`key.hashCode().toLong() and 0xFFFFFFFFL`) so plaintext key names are never stored in C++.
5. Collect all `PACKAGE_NAME_*` entries into `VALID_PACKAGE_NAMES_ENC`.
6. Write `gen_secrets.h` containing:
   - `AES_KEY` (`std::vector<uint8_t>`)
   - `AES_IV` (`std::vector<uint8_t>`)
   - `OFFICIAL_RELEASE_SIGNATURE_ENC` (`std::vector<uint8_t>`)
   - `VALID_PACKAGE_NAMES_ENC` (`std::vector<std::vector<uint8_t>>`)
   - `SECRETS_REGISTRY` (`std::map<uint32_t, std::vector<uint8_t>>`)

### Step 2.3: Wire Gradle Task to `preBuild`
In `app/build.gradle.kts` (and any library module that has its own native secrets):

```kotlin
val generateSecretsHeader = tasks.register("generateSecretsHeader") {
    val secretsFile = rootProject.file("secrets.properties")
    inputs.file(secretsFile)

    val outputDir = file("src/main/cpp") // or file("cpp")
    outputs.file(file("$outputDir/gen_secrets.h"))

    doLast {
        // Load properties, exclude signing credentials (RELEASE_*, OFFICIAL_RELEASE_SIGNATURE)
        // Add defaultConfig.applicationId and all productFlavor applicationIds as PACKAGE_NAME_*
        // Call SecretsGenerator.generateHeader(project, outputDir, secretRegistry)
    }
}

tasks.named("preBuild") {
    dependsOn(generateSecretsHeader)
}
```

### Step 2.4: Native C++ Decryption & Caller Verification
Create/copy into `src/main/cpp/` (or `cpp/`):
- `aes.h`: Self-contained AES-128-CBC decryptor with PKCS#7/PKCS#5 unpadding (`AES128::decrypt_cbc_to_string`).
- `sha256.h`: Self-contained SHA-256 hasher (`SHA256::hash`) to hash the APK signing certificate bytes.
- `native-secrets.cpp`:
  - `getSecretByHash(uint32_t keyHash)`: Looks up `SECRETS_REGISTRY`, decrypts via `AES128::decrypt_cbc_to_string`.
  - `getAppDetails(JNIEnv*, jobject context, ...)`: Queries `Context.getPackageName()` and `PackageManager.getPackageInfo` (`GET_SIGNING_CERTIFICATES = 0x08000000`, fallback `GET_SIGNATURES = 0x00000040`), computes uppercase colon-separated SHA-256 fingerprint via `SHA256::hash`.
  - `verifyCaller(...)`:
    - Verifies `packageName` matches one of the decrypted `VALID_PACKAGE_NAMES_ENC` (or `validPkg + ".debug"` in debug). Calls `abort()` on mismatch.
    - When `#if defined(RELEASE_BUILD) && RELEASE_BUILD == 1`, verifies runtime signing certificate SHA-256 matches decrypted `OFFICIAL_RELEASE_SIGNATURE_ENC`. Calls `abort()` on mismatch.
  - JNI entry point `Java_<pkg>_SecureKeys_getSecret(JNIEnv*, jclass, jobject context, jint keyHash)`:
    - Always runs `verifyCaller()` first (never skip in core/library modules either).
    - Decrypts secret, converts to `jstring`, and **zeroizes** the temporary `std::string` buffer (`std::fill` / `memset`) before returning.

### Step 2.5: Hardened `CMakeLists.txt`
```cmake
cmake_minimum_required(VERSION 3.22.1)
project("native-secrets")

add_library(native-secrets SHARED native-secrets.cpp)
find_library(log-lib log)
target_link_libraries(native-secrets ${log-lib})

# Android 15+ 16 KB page alignment
target_link_options(native-secrets PRIVATE "-Wl,-z,max-page-size=16384")

string(TOUPPER "${CMAKE_BUILD_TYPE}" uppercase_CMAKE_BUILD_TYPE)
if (uppercase_CMAKE_BUILD_TYPE STREQUAL "RELEASE" OR uppercase_CMAKE_BUILD_TYPE STREQUAL "RELWITHDEBINFO")
    target_compile_definitions(native-secrets PRIVATE RELEASE_BUILD=1)
    target_compile_options(native-secrets PRIVATE -fvisibility=hidden -fvisibility-inlines-hidden)
    target_link_options(native-secrets PRIVATE "-Wl,--strip-all")
else()
    target_compile_definitions(native-secrets PRIVATE RELEASE_BUILD=0)
endif()
```
Configure `externalNativeBuild { cmake { path("..."); version = "3.22.1" } }` in `app/build.gradle.kts`.

### Step 2.6: Kotlin Bridge (`SecureKeys.kt`)
```kotlin
object SecureKeys {
    init {
        System.loadLibrary("native-secrets")
    }

    private var appContext: Context? = null

    fun initialize(context: Context) {
        appContext = context.applicationContext
    }

    private external fun getSecret(context: Context, keyHash: Int): String

    fun getSecret(keyName: String): String {
        val context = appContext
            ?: error("SecureKeys.initialize(context) must be called in Application.onCreate()")
        return getSecret(context, keyName.hashCode())
    }
}
```
Call `SecureKeys.initialize(this)` inside `Application.onCreate()`, and keep `SecureKeys` in ProGuard rules.

---

## Verification Checklist

1. **Generate & Build Debug**: Run `./gradlew :app:assembleDebug` and verify `gen_secrets.h` is generated and not tracked by `git status`.
2. **Build Release**: Run `./gradlew :app:assembleRelease` and verify R8 completes without missing-class or JNI errors.
3. **Verify Obfuscation**: Inspect `app/build/outputs/mapping/<variant>Release/mapping.txt` to confirm class/method/package names use entries from `proguard-dictionary.txt` and `SecureKeys` is preserved.
4. **Verify Zero Plaintext Secrets in `.so`**: Run `strings` on the compiled `libnative-secrets.so` (inside the release APK) to confirm none of the secret values or secret key names appear in plaintext.
5. **Verify Runtime Retrieval**: Launch the release-signed APK and confirm secrets resolve properly; optionally test that a repackaged/re-signed APK aborts on `verifyCaller()`.
