---
name: android-build-variants-config
description: >-
  Configures Android Gradle build variants and product flavors (DEV, QA, RELEASE/PROD)
  with type-safe Kotlin enum access (e.g. BuildEnv.DEV / BuildEnv.QA / BuildEnv.RELEASE),
  isolated applicationIdSuffix, per-environment BuildConfig fields, and Clean Architecture
  injection. Use when setting up or modifying Android environments, flavors, buildTypes,
  or environment-specific flags and base URLs.
---

# Android Build Variants & Type-Safe Environment Config

Skill ini membakukan konfigurasi Build Variants (`DEV`, `QA`, `RELEASE`) di Gradle Kotlin DSL (`build.gradle.kts`) sekaligus menyediakan **type-safe Kotlin Enum** agar pengecekan environment di seluruh aplikasi aman, konsisten, dan bebas string comparison mentah (`BuildConfig.FLAVOR == "dev"`).

## 1. Pemisahan `productFlavors` vs `buildTypes`
- Gunakan **`productFlavors`** (dimensi `"environment"`) untuk membedakan target environment (`dev`, `qa`, `prod`/`release`), dan **`buildTypes`** untuk perilaku kompilasi (`debug`, `release`).
- Wajib aktifkan `buildFeatures { buildConfig = true }` (wajib sejak AGP 8+).
- Berikan `applicationIdSuffix` dan `versionNameSuffix` pada `dev` dan `qa` agar ketiga varian aplikasi bisa terpasang bersamaan di satu perangkat pengujian.
- Berikan nama aplikasi berbeda via `resValue` agar QA/developer mudah membedakan launcher icon di device.

```kotlin
// app/build.gradle.kts
android {
    buildFeatures {
        buildConfig = true
    }

    flavorDimensions += "environment"

    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
            versionNameSuffix = "-dev"
            resValue("string", "app_name", "MyApp Dev")
            buildConfigField("String", "BUILD_ENV", "\"DEV\"")
            buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com/\"")
        }
        create("qa") {
            dimension = "environment"
            applicationIdSuffix = ".qa"
            versionNameSuffix = "-qa"
            resValue("string", "app_name", "MyApp QA")
            buildConfigField("String", "BUILD_ENV", "\"QA\"")
            buildConfigField("String", "BASE_URL", "\"https://qa-api.example.com/\"")
        }
        create("prod") {
            dimension = "environment"
            resValue("string", "app_name", "MyApp")
            buildConfigField("String", "BUILD_ENV", "\"RELEASE\"")
            buildConfigField("String", "BASE_URL", "\"https://api.example.com/\"")
        }
    }

    buildTypes {
        debug {
            isDebuggable = true
            isMinifyEnabled = false
        }
        release {
            isDebuggable = false
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

## 2. Type-Safe Environment Enum (Pengganti String Comparison)
- **Hindari menamai enum persis `Build`** karena bentrok dengan `android.os.Build` bawaan Android SDK (rawan salah import). Gunakan nama yang aman dan ringkas seperti `BuildEnv` (atau `AppBuild` / `BuildVariant`).
- Jika proyek/user secara eksplisit menginginkan pemanggilan `Build.DEV` / `Build.QA` / `Build.RELEASE`, letakkan di package khusus dan pastikan tidak ada bentrok import dengan `android.os.Build` (gunakan import alias jika dipakai di file yang sama).
- Parsing dari `BuildConfig.BUILD_ENV` wajib **null-safe** (tanpa `!!`) dengan fallback yang aman (`RELEASE` agar fitur debug tidak pernah bocor ke produksi).

```kotlin
// Layer domain (pure Kotlin, bebas import BuildConfig/Android SDK)
enum class BuildEnv {
    DEV,
    QA,
    RELEASE;

    val isDev: Boolean get() = this == DEV
    val isQa: Boolean get() = this == QA
    val isRelease: Boolean get() = this == RELEASE
    val isNonProd: Boolean get() = this != RELEASE

    companion object {
        fun fromRaw(raw: String?): BuildEnv =
            entries.firstOrNull { it.name.equals(raw, ignoreCase = true) } ?: RELEASE
    }
}
```

```kotlin
// Layer app / DI (Hilt/Koin) — satu-satunya tempat membaca BuildConfig
@Module
@InstallIn(SingletonComponent::class)
object BuildConfigModule {
    @Provides
    @Singleton
    fun provideBuildEnv(): BuildEnv = BuildEnv.fromRaw(BuildConfig.BUILD_ENV)
}
```

```kotlin
// Contoh pemakaian yang bersih & type-safe
when (buildEnv) {
    BuildEnv.DEV -> enableVerboseLogging()
    BuildEnv.QA -> enableChuckerInspector()
    BuildEnv.RELEASE -> disableDebugTools()
}
```

## 3. Aturan Keamanan & Kebersihan Varian
- **Dilarang hardcode secrets** (API key privat, client secret, signing password) di `build.gradle.kts` yang masuk Git. Baca dari `local.properties` atau environment variable CI/CD.
- **Isolasi Debug Tools**: Library seperti Chucker, LeakCanary, atau logging interceptor level `BODY` hanya boleh diaktifkan pada `BuildEnv.DEV` / `BuildEnv.QA` (atau `debugImplementation`), tidak pernah aktif di `BuildEnv.RELEASE`.
- **Clean Architecture Compliance**: Layer `domain` hanya mengenal enum `BuildEnv` (atau interface `AppConfig`), tidak pernah meng-import `BuildConfig` secara langsung.

## Checklist Audit & Verifikasi
1. Pastikan tidak ada perbandingan string mentah seperti `BuildConfig.FLAVOR == "qa"` di seluruh codebase; ganti seluruhnya dengan `BuildEnv` enum.
2. Pastikan `applicationIdSuffix` terpasang di `dev` dan `qa` agar tidak menimpa build `prod`.
3. Pastikan tidak ada secret/password hardcoded di `build.gradle.kts`.
4. Verifikasi kompilasi semua varian:
   - `./gradlew assembleDevDebug`
   - `./gradlew assembleQaDebug`
   - `./gradlew assembleProdRelease`
