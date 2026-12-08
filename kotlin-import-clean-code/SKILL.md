---
name: kotlin-import-clean-code
description: >-
  Enforces strict Kotlin/Android import hygiene and unused/dead code elimination.
  Prevents unused imports, wildcard imports, wrong-package imports, redundant FQN
  usage, unused variables/parameters/functions/classes/resources, and commented-out
  code. Use whenever writing, editing, refactoring, or reviewing Android Kotlin code
  to keep files clean, readable, fast to compile, and free of lint warnings.
---

# Kotlin Import Hygiene & Unused Code Cleaner

Skill ini memastikan setiap file Kotlin dan resource Android tetap bersih dari import bermasalah maupun dead/unused code setiap kali kode dibuat, diubah, atau di-refactor.

## Mengapa Ini Penting
- **Mencegah bug halus akibat salah import**: Di Android/Compose banyak simbol bernama sama lintas package (mis. `Modifier`, `Color`, `Flow`, `Result`, `State`). Salah import bisa menyebabkan compile error atau perilaku runtime yang keliru.
- **Menjaga batas arsitektur**: Memeriksa blok `import` adalah cara tercepat mendeteksi kebocoran layer (mis. `android.*` atau `androidx.*` masuk ke layer `domain`).
- **Build lebih cepat & diff lebih bersih**: Import dan kode mati yang menumpuk memperlambat incremental compilation, memperbanyak warning linter, dan mengotori Git diff saat code review.

## 1. Aturan Import Hygiene
- **Wajib Hapus Unused Imports**:
  - Setiap selesai mengedit atau me-refactor file, periksa seluruh blok `import` di bagian atas dan hapus semua import yang tidak lagi dipakai.
- **Hindari Wildcard Imports (`import package.*`)**:
  - Gunakan explicit import agar asal setiap simbol terlihat jelas, mencegah name shadowing, dan memudahkan review.
- **Validasi Asal Package (Anti Wrong-Package Import)**:
  - Pastikan simbol di-import dari package yang tepat (mis. `kotlinx.coroutines.flow.Flow` bukan `java.util.concurrent.Flow`; `androidx.compose.ui.Modifier` bukan `java.lang.reflect.Modifier`).
  - Pastikan file di layer `domain` tidak memiliki import `android.*`, `androidx.*`, Room, atau Retrofit (selaras dengan `android-architecture-guard`).
- **Hindari Fully Qualified Name (FQN) di Body Kode**:
  - Jangan menulis `com.example.app.domain.model.User` berulang di dalam fungsi. Pindahkan ke blok `import`.
  - Jika terjadi bentrok nama antar class (mis. entity vs domain model), gunakan `import ... as ...` yang deskriptif (mis. `import com.app.data.UserEntity as DataUser`).

## 2. Aturan Clean Code & Penghapusan Unused Code
- **Unused Variables, Properties, Parameters, & Functions**:
  - Hapus local variable, private property, helper function `private`, dan parameter fungsi yang tidak terpakai.
  - Untuk parameter lambda atau destructuring yang wajib ada secara signature tetapi tidak digunakan, ganti namanya dengan underscore (`_`).
- **Dead Code & Orphaned Files/Resources**:
  - Hapus class, mapper, UseCase, extension function, string resource (`strings.xml`), drawable, atau layout XML yang sudah tidak direferensikan.
  - **Hati-hati sebelum menghapus simbol `public` atau resource**: Cek seluruh workspace terlebih dahulu untuk memastikan tidak dipakai via XML, Dependency Injection (Hilt/Koin), Reflection/Serialization, atau ProGuard/R8 rules.
- **Larangan Commented-Out Code & Debug Leftovers**:
  - Dilarang meninggalkan potongan kode lama yang di-comment (`// val legacy = ...`). Gunakan riwayat Git jika suatu saat dibutuhkan kembali.
  - Hapus `println(...)`, `Log.d(...)` debug sementara, dan `TODO` usang yang sudah selesai dikerjakan.
- **Hapus Redundant Code**:
  - Sederhanakan kondisi redundant (`if (isReady == true)` -> `if (isReady)`), cast tidak perlu, blok `else` setelah `return`, serta kurung/wrapper kosong yang tidak diperlukan.

## Checklist Audit & Verifikasi
1. Tinjau ulang bagian `import` di setiap file yang disentuh: pastikan 0 unused import, 0 wildcard import yang tidak perlu, dan 0 wrong-package import.
2. Tinjau setiap file yang diedit untuk memastikan tidak ada variabel, parameter, fungsi `private`, atau kode ter-comment yang tertinggal.
3. Jalankan pemeriksaan linter/static analysis yang tersedia di proyek:
   - `./gradlew ktlintCheck` dan/atau `./gradlew detekt` (jika terpasang)
   - `./gradlew lintDebug`
4. Pastikan kompilasi dan test tetap hijau tanpa warning baru: `./gradlew testDebugUnitTest`.
