---
name: gradle-build-optimizer
description: >-
  Optimizes Android Gradle build speed and dependency hygiene: migrates kapt to KSP,
  centralizes dependencies in libs.versions.toml Version Catalog, enables Gradle
  Configuration Cache and Build Cache, and audits unused or heavy transitive dependencies.
  Use when speeding up builds, updating Gradle files, or cleaning up dependencies.
---

# Gradle & Build Optimizer

Skill ini mempercepat waktu kompilasi proyek Android dan menjaga kebersihan manajemen dependensi Gradle.

## 1. Migrasi `kapt` ke KSP
- Identifikasi seluruh penggunaan `kapt(...)` dan plugin `kotlin-kapt` di file `build.gradle.kts` / `build.gradle`.
- Migrasikan annotation processor yang sudah mendukung KSP (seperti Room, Hilt/Dagger, Moshi, Glide, Epoxy) ke `com.google.devtools.ksp` dan ganti deklarasi menjadi `ksp(...)`.
- Hapus plugin `kotlin-kapt` sepenuhnya bila tidak ada lagi processor yang membutuhkannya.

## 2. Version Catalog (`gradle/libs.versions.toml`)
- Dilarang menulis string koordinat dependensi atau versi secara hardcoded di `build.gradle.kts` modul (mis. `"androidx.core:core-ktx:1.13.1"`).
- Pusatkan semua versi, library, bundle, dan plugin di `gradle/libs.versions.toml` dan referensikan via `libs.*` / `alias(libs.plugins.*)`.

## 3. Gradle Configuration Cache & Build Cache
- Pastikan properti berikut aktif di `gradle.properties`:
  ```properties
  org.gradle.caching=true
  org.gradle.configuration-cache=true
  org.gradle.parallel=true
  ```
- Jaga kompatibilitas Configuration Cache pada custom Gradle task:
  - Dilarang mengakses `project` saat execution phase (`doLast`/`doFirst`).
  - Gunakan `@Input`, `@Output`, dan `Provider`/`Property` API secara eksplisit.

## 4. Audit Dependensi & Enkapsulasi Modul
- Gunakan `implementation` sebagai default; gunakan `api` hanya jika tipe dari dependensi tersebut benar-benar diekspos pada public API modul.
- Deteksi dependensi tidak terpakai atau transitif yang berat (mis. library besar seperti Guava penuh, Apache Commons, atau duplicate JSON parser) dengan:
  - `./gradlew :<module>:dependencies --configuration releaseRuntimeClasspath`
  - Atau rekomendasikan `com.autonomousapps.dependency-analysis` untuk audit otomatis.

## Langkah Verifikasi
1. Jalankan dry-run / build untuk memastikan Configuration Cache bekerja tanpa error:
   `./gradlew assembleDebug --configuration-cache`
2. Pastikan tidak ada sisa konfigurasi `kapt` yang tidak diperlukan.
