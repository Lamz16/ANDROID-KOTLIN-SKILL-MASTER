---
name: app-size-startup-optimizer
description: >-
  Reduces Android APK/AAB size and improves cold startup time. Configures R8 code
  shrinking and resource shrinking, tightens ProGuard/R8 rules, defers heavy
  Application.onCreate initialization via lazy init or Jetpack App Startup, sets up
  Baseline Profiles, and optimizes image assets to WebP/AVIF or Vector Drawables.
  Use when optimizing release builds, APK size, ProGuard rules, or app launch latency.
---

# App Size & Startup Optimizer

Skill ini mengoptimalkan ukuran rilis aplikasi (APK/AAB) serta mempercepat waktu Cold Start (TTID/TTFD).

## 1. Code Shrinking & Obfuscation (R8 / ProGuard)
- Pada `buildTypes.release` di modul `app`, wajib aktifkan:
  ```kotlin
  release {
      isMinifyEnabled = true
      isShrinkResources = true
      proguardFiles(
          getDefaultProguardFile("proguard-android-optimize.txt"),
          "proguard-rules.pro"
      )
  }
  ```
- **Audit Aturan R8/ProGuard**:
  - **Dilarang keras** menggunakan wildcard terlalu longgar yang mematikan optimasi R8, seperti:
    `-keep class com.yourapp.** { *; }` atau `-dontobfuscate` / `-dontoptimize`.
  - Gunakan `@Keep` secara selektif pada model serialisasi/reflection atau aturan `-keep` yang sangat spesifik hanya pada package DTO tertentu.
- Pastikan rilis distribusi menggunakan Android App Bundle (`./gradlew bundleRelease`) bukan monolithic APK.

## 2. Optimasi Cold Start (`Application.onCreate()`)
- Jaga `Application.onCreate()` tetap sangat ringan (< 16ms sebisa mungkin).
- Pindahkan inisialisasi SDK pihak ketiga (analytics, crash reporting, image loader, logging) keluar dari blok sinkron di `onCreate()` menggunakan:
  - **Lazy initialization** (`by lazy` atau inisialisasi saat pertama kali dibutuhkan).
  - **Jetpack App Startup** (`androidx.startup.Initializer`) untuk mengonsolidasikan `ContentProvider` dan mendukung lazy init.
  - Background thread untuk inisialisasi yang tidak dibutuhkan di frame pertama.
- **Baseline Profiles**:
  - Siapkan modul `baselineprofile` (plugin `androidx.baselineprofile`) untuk jalur kritis: cold start, layar utama, dan scroll list utama agar ART melakukan AOT compilation saat instalasi.

## 3. Optimasi Aset & Resource
- Konversi aset raster PNG/JPG non-transparan/transparan ke **WebP** (atau **AVIF** untuk API 31+) dengan kualitas seimbang.
- Gunakan **Vector Drawable** (`*.xml`) untuk ikon dan ilustrasi sederhana, hapus duplikasi PNG multi-density (`mdpi`–`xxxhdpi`) bila sudah digantikan Vector Drawable.
- Aktifkan filtering resource bahasa/density bila proyek hanya menargetkan bahasa tertentu (`androidResources { localeFilters += listOf("id", "en") }`).

## Langkah Verifikasi
1. Build rilis untuk memvalidasi aturan R8 tanpa missing class warning:
   `./gradlew bundleRelease`
2. Periksa `mapping.txt` dan `usage.txt` di `app/build/outputs/mapping/release/` untuk memastikan shrinking berjalan efektif.
