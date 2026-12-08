---
name: android-security-auditor
description: >-
  Audits and hardens Android Kotlin Native applications against common mobile
  security vulnerabilities: secure token/PII storage (Android Keystore/Tink +
  encrypted DataStore), network security config (no cleartext HTTP in RELEASE),
  no sensitive logging, AndroidManifest hardening, deep-link validation, and
  WebView security. Use when implementing authentication, storage, networking,
  WebViews, deep links, or reviewing Android code for production release.
---

# Android Security Auditor

Skill ini menjaga keamanan aplikasi Android Kotlin Native dari celah umum produksi seperti kebocoran token, trafik tidak terenkripsi, komponen terekspose, dan logging data sensitif.

## 1. Penyimpanan Data Sensitif (Token, Credential, PII)
- **Dilarang keras** menyimpan access token, refresh token, PIN, API key privat, atau PII di `SharedPreferences` biasa, `DataStore` plaintext, Room tanpa enkripsi, atau file eksternal.
- **Wajib** mengenkripsi data sensitif menggunakan **Android Keystore + Tink (AEAD)** yang dikombinasikan dengan Jetpack **DataStore** (atau SQLCipher untuk database lokal sensitif).
- Catatan: Hindari `androidx.security:security-crypto` (`EncryptedSharedPreferences`) untuk proyek baru karena sudah deprecated; prioritaskan DataStore + Tink/Keystore.
- Jangan menyimpan rahasia/API key privat secara hardcoded di source code Kotlin, `strings.xml`, atau `build.gradle.kts` yang masuk ke Git.

## 2. Keamanan Jaringan (Network Security)
- **Blokir Cleartext HTTP di Produksi**:
  - Di `res/xml/network_security_config.xml`, wajib set `cleartextTrafficPermitted="false"` sebagai default (hanya boleh diizinkan pada flavor `dev` jika benar-benar dibutuhkan untuk local server).
  - Dilarang menaruh `android:usesCleartextTraffic="true"` pada `AndroidManifest.xml` utama.
- **Validasi Sertifikat TLS**:
  - Dilarang memasang custom `TrustManager` atau `HostnameVerifier` yang menerima semua sertifikat (`return true`) — bahkan di kode sementara.
  - Gunakan Certificate Pinning (via `network_security_config.xml` atau OkHttp `CertificatePinner`) untuk endpoint berisiko tinggi bila disyaratkan proyek.

## 3. Larangan Logging Data Sensitif
- **Dilarang** mencetak `Authorization` header, Bearer token, password, OTP, atau PII ke `Logcat` / `Timber` / Crashlytics.
- `HttpLoggingInterceptor` dengan level `BODY` atau `HEADERS` hanya boleh aktif pada `BuildEnv.DEV` / `BuildEnv.QA` (selaras dengan `android-build-variants-config`) dan wajib di-redact untuk header `Authorization`/`Cookie`.

## 4. Hardening `AndroidManifest.xml`, Intent & Deep Link
- Periksa seluruh komponen (`activity`, `service`, `receiver`, `provider`) yang memiliki `android:exported="true"`: pastikan hanya komponen yang memang harus diakses aplikasi luar (mis. launcher Activity atau deep link publik) yang diekspose.
- Set `android:allowBackup="false"` atau definisikan `android:dataExtractionRules` & `android:fullBackupContent` secara ketat agar token/data sensitif tidak ikut ter-backup ke cloud/ADB.
- Validasi seluruh input dari `Intent` / Deep Link (scheme, host, path, query parameter) sebelum dipakai untuk navigasi, query database, atau request API. Jangan gunakan `!!` saat membaca `intent.extras` atau `intent.data`.

## 5. Keamanan `WebView` (Jika Digunakan)
- Nonaktifkan `javaScriptEnabled` kecuali benar-benar diperlukan.
- Nonaktifkan akses file lokal: `allowFileAccess = false`, `allowContentAccess = false`.
- Dilarang memuat URL dari input eksternal tanpa whitelist domain (`https://` only).
- Hati-hati dengan `@JavascriptInterface`; jangan pernah mengekspose fungsi sensitif ke halaman pihak ketiga yang tidak tepercaya.

## 6. Layar Sensitif (Opsional sesuai Kebutuhan Bisnis)
- Untuk layar pembayaran, PIN, OTP, atau data perbankan, pertimbangkan `WindowManager.LayoutParams.FLAG_SECURE` di `BuildEnv.RELEASE` untuk mencegah screenshot dan preview di Recent Apps.

## Checklist Audit & Verifikasi
1. Cari `usesCleartextTraffic`, `TrustAll`, `HostnameVerifier`, `SharedPreferences`, dan `Log.`/`println` di kode produksi.
2. Periksa `AndroidManifest.xml` untuk `android:exported="true"` dan konfigurasi backup.
3. Pastikan interceptor logging tidak aktif di `BuildEnv.RELEASE` dan tidak mencatat header `Authorization`.
4. Jalankan `./gradlew lintDebug` untuk menangkap warning keamanan bawaan Android Lint.
