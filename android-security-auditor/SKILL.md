---
name: android-security-auditor
description: >-
  Audits and hardens Android Kotlin Native source code, AndroidManifest.xml, and
  Gradle configs against OWASP MASVS defensive standards: secure storage (Keystore/Tink
  + DataStore), modern cryptography, biometric/session safety, network security config,
  IPC/Intent/PendingIntent/ContentProvider/WebView hardening, and build hygiene.
  Use when implementing authentication, storage, networking, IPC, WebViews, deep links,
  or reviewing Android source code for production readiness.
---

# Android Security Auditor (OWASP MASVS Defensive Guide)

Skill ini menjaga keamanan aplikasi Android Kotlin Native langsung dari **source code, `AndroidManifest.xml`, dan konfigurasi Gradle** berdasarkan prinsip defensif **OWASP MASVS** (Storage, Crypto, Auth, Network, Platform, Code).

---

## 1. MASVS-STORAGE — Penyimpanan Data, Cache & Kebocoran UI
- **Enkripsi Data Sensitif**:
  - **Dilarang keras** menyimpan access token, refresh token, PIN, API key privat, atau PII di `SharedPreferences` biasa, `DataStore` plaintext, Room tanpa enkripsi, atau external storage.
  - **Wajib** mengenkripsi data sensitif menggunakan **Android Keystore + Tink (AEAD)** yang dikombinasikan dengan Jetpack **DataStore** (atau SQLCipher untuk database lokal sensitif).
  - Hindari `androidx.security:security-crypto` (`EncryptedSharedPreferences`) untuk proyek baru karena sudah deprecated.
- **File & Backup Hygiene**:
  - Simpan file privat hanya di `context.filesDir` atau `context.noBackupFilesDir`.
  - Berbagi file ke aplikasi lain wajib melalui `FileProvider` dengan URI permission sementara (`FLAG_GRANT_READ_URI_PERMISSION`), **dilarang** mengekspos `file://` URI.
  - Set `android:allowBackup="false"` atau definisikan `android:dataExtractionRules` & `android:fullBackupContent` secara ketat agar token/database sensitif tidak ikut ter-backup.
- **Clipboard, Log & Layar Sensitif**:
  - **Dilarang** mencetak `Authorization` header, token, password, OTP, atau PII ke `Logcat`, `Timber`, atau Crashlytics.
  - Jika menyalin teks sensitif ke clipboard, tandai `ClipDescription.EXTRA_IS_SENSITIVE = true` (Android 13+).
  - Untuk layar pembayaran, PIN, atau OTP di `BuildEnv.RELEASE`, aktifkan `WindowManager.LayoutParams.FLAG_SECURE` untuk mencegah screenshot dan thumbnail di Recent Apps.
- **Zero Hardcoded Secrets**:
  - Jangan pernah menaruh API key privat, client secret, atau signing password di file Kotlin, `strings.xml`, atau `build.gradle.kts` yang masuk Git.

---

## 2. MASVS-CRYPTO — Kriptografi Modern & Manajemen Kunci
- **Algoritma Wajib**:
  - Enkripsi simetris: **AES-256-GCM** (authenticated encryption). **Dilarang** menggunakan mode `ECB` (`AES/ECB/...`) atau algoritma lemah (`DES`, `3DES`, `RC4`).
  - Hashing: **SHA-256** atau **SHA-512** (dilarang `MD5` / `SHA-1` untuk keperluan keamanan).
  - Password/Key derivation: **Argon2** atau **PBKDF2WithHmacSHA256** dengan iterasi tinggi dan random salt.
- **Randomness & Kunci**:
  - Wajib gunakan `java.security.SecureRandom` (dilarang `java.util.Random` / `kotlin.random.Random` untuk token, nonce, atau IV).
  - Jangan pernah hardcode key, salt, atau IV statis.
  - Simpan kunci kriptografi di **Android Keystore** (`AndroidKeyStore`) dengan hardware-backed / StrongBox bila perangkat mendukung.

---

## 3. MASVS-AUTH — Autentikasi, Session & Biometrik
- **Biometric Authentication**:
  - Untuk aksi berisiko tinggi (transaksi, buka kunci token), ikat `BiometricPrompt` dengan `CryptoObject` berbasis kunci Android Keystore (`setUserAuthenticationRequired(true)`), bukan hanya mengandalkan callback boolean `onAuthenticationSucceeded`.
- **Session Lifecycle**:
  - Saat logout atau session berakhir permanen (`401` setelah refresh gagal), wajib hapus seluruh token, bersihkan tabel Room sensitif, dan reset in-memory state.
  - Jangan menyimpan password/PIN/token mentah di `SavedStateHandle` atau `Bundle`.

---

## 4. MASVS-NETWORK — Keamanan Jaringan & TLS
- **Blokir Cleartext HTTP di Produksi**:
  - Definisikan `res/xml/network_security_config.xml` dengan `cleartextTrafficPermitted="false"` sebagai default (hanya boleh dilonggarkan pada source set `dev` jika benar-benar perlu untuk local server).
  - **Dilarang** menaruh `android:usesCleartextTraffic="true"` di `AndroidManifest.xml` utama.
- **Validasi TLS & Pinning**:
  - **Dilarang keras** membuat custom `TrustManager` atau `HostnameVerifier` yang menerima semua sertifikat (`return true`).
  - Pertimbangkan Certificate Pinning (dengan backup pin & mekanisme rotasi) untuk endpoint sensitif.
- **Logging Interceptor**:
  - `HttpLoggingInterceptor` level `BODY`/`HEADERS` hanya boleh aktif pada `BuildEnv.DEV`/`BuildEnv.QA` (selaras dengan `android-build-variants-config`) dan wajib me-redact header `Authorization` & `Cookie`.

---

## 5. MASVS-PLATFORM — Hardening Manifest, IPC, Intent, PendingIntent & WebView
- **Exported Components**:
  - Audit seluruh `activity`, `service`, `receiver`, dan `provider` di `AndroidManifest.xml`.
  - Set `android:exported="false"` untuk semua komponen internal. Komponen dengan `android:exported="true"` harus benar-benar dibutuhkan publik atau dilindungi custom `signature`-level permission.
- **Intent & Deep Link Validation**:
  - Validasi ketat `scheme`, `host`, `path`, dan seluruh query parameter dari `Intent`/Deep Link sebelum dipakai untuk navigasi, query DB, atau API call.
  - Gunakan **explicit `Intent`** untuk komunikasi internal; hindari implicit `Intent` untuk mengirim data sensitif.
  - Jangan meneruskan nested `Intent` mentah yang berasal dari input eksternal ke `startActivity()` / `sendBroadcast()` (mencegah *confused deputy*).
  - Jangan gunakan `!!` saat membaca `intent.extras` atau `intent.data` (selaras dengan `android-architecture-guard`).
- **PendingIntent Safety**:
  - Wajib gunakan `PendingIntent.FLAG_IMMUTABLE` sebagai default.
  - Jika `FLAG_MUTABLE` mutlak diperlukan (mis. inline reply notification), wajib bungkus **explicit `Intent`** dengan target package & class yang jelas.
- **ContentProvider, SQL & Path Traversal**:
  - Wajib gunakan parameterized query (`?` / binding Room `@Query`), dilarang konkatenasi string SQL mentah.
  - Saat membuka file berdasarkan nama/path dari input eksternal, validasi `file.canonicalPath.startsWith(baseDir.canonicalPath)` untuk mencegah *path traversal* (`../`).
- **WebView Hardening**:
  - Set `javaScriptEnabled = false` secara default; aktifkan hanya jika perlu pada domain terpercaya.
  - Wajib set `allowFileAccess = false`, `allowContentAccess = false`, `allowFileAccessFromFileURLs = false`, dan `allowUniversalAccessFromFileURLs = false`.
  - Validasi URL dengan whitelist domain `https://` di `shouldOverrideUrlLoading`.
  - Hindari `@JavascriptInterface` untuk halaman pihak ketiga yang tidak dikontrol penuh.
- **Tapjacking Protection**:
  - Pada layar/tombol aksi kritis (persetujuan pembayaran, konfirmasi izin), pertimbangkan `filterTouchesWhenObscured = true`.

---

## 6. MASVS-CODE — Kebersihan Build, Validasi & Integritas
- **Release Build Hardening**:
  - Pastikan `isDebuggable = false`, `isMinifyEnabled = true`, dan `isShrinkResources = true` di `buildTypes.release` (selaras dengan `app-size-startup-optimizer`).
- **Supply Chain & Dependensi**:
  - Jaga dependensi di `libs.versions.toml` tetap ter-update dan bebas dari CVE kritis yang diketahui.
- **Integritas Aplikasi (Opsional untuk App Berisiko Tinggi)**:
  - Jika aplikasi memerlukan verifikasi integritas perangkat/aplikasi (mis. fintech), gunakan **Play Integrity API** dengan verifikasi verdict di **backend server**, bukan hanya pengecekan di sisi client.

---

## Checklist Audit & Verifikasi Source Code
1. **Storage & Crypto**: Cari `SharedPreferences`, `AES/ECB`, `MD5`, `SHA-1`, `java.util.Random`, dan key/token hardcoded.
2. **Network**: Cari `usesCleartextTraffic`, `TrustManager`, `HostnameVerifier`, `HttpLoggingInterceptor`, dan `Log.`/`println`.
3. **Manifest & IPC**: Periksa semua `android:exported="true"`, `allowBackup`, `FLAG_MUTABLE`, `setJavaScriptEnabled(true)`, `addJavascriptInterface`, dan query SQL non-parameterized.
4. **Verifikasi Otomatis**:
   - `./gradlew lintDebug` (periksa semua security warning Android Lint)
   - `./gradlew testDebugUnitTest`
