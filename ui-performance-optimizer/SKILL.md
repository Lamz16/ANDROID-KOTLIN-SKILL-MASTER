---
name: ui-performance-optimizer
description: >-
  Audits and optimizes Android UI rendering performance for both Jetpack Compose
  and XML/View layouts. Use when fixing jank, dropped frames, excessive recomposition,
  slow LazyColumn/LazyRow scrolling, deep XML hierarchies, or RecyclerView lag.
---

# UI Performance & Rendering Optimizer

Skill ini mengoptimalkan performa rendering UI di Jetpack Compose maupun XML/View agar mencapai frame rate stabil (60/120fps) tanpa jank.

## 1. Jetpack Compose Rules
- **Lazy Layouts (`LazyColumn`, `LazyRow`, `LazyVerticalGrid`)**:
  - **Wajib** menyertakan parameter `key = { item -> item.id }` yang stabil dan unik agar Compose tidak merekomposisi seluruh item saat list berubah.
  - **Wajib** menyertakan `contentType = { item -> item.type }` untuk daftar heterogen agar slot komposisi bisa digunakan ulang secara efisien.
- **Derived State**:
  - Gunakan `remember { derivedStateOf { ... } }` untuk state turunan yang berubah lebih jarang daripada sumbernya (misalnya `showScrollToTopButton` dari `lazyListState.firstVisibleItemIndex > 0`).
- **Stabilitas Class & Koleksi**:
  - Anotasi model UI state dengan `@Immutable` atau `@Stable` bila memenuhi kontrak stabilitas, atau gunakan `kotlinx.collections.immutable` (`ImmutableList`) alih-alih `List` biasa pada parameter Composable yang sering direkomposisi.
  - Hindari lambda yang menangkap objek tidak stabil secara langsung; gunakan method reference (`viewModel::onEvent`) atau `remember` jika diperlukan.
- **Bebas Alokasi & Logika Berat di Composable**:
  - Dilarang melakukan sorting, filtering besar, parsing JSON/tanggal, atau instansiasi `Regex`/`SimpleDateFormat` langsung di dalam fungsi `@Composable`. Pindahkan ke `ViewModel`/UseCase atau bungkus dengan `remember(keys)`.
- **Defer State Reads**:
  - Baca state yang berubah cepat (animasi, scroll offset) di fase Layout/Draw menggunakan lambda modifier seperti `Modifier.offset { IntOffset(...) }` atau `Modifier.graphicsLayer { ... }` alih-alih membaca di fase Composition.

## 2. XML / View Rules (Jika Proyek Masih Menggunakan View)
- **Ratakan Hierarki Layout**:
  - Hindari `LinearLayout` bersarang dengan `layout_weight` atau hierarki > 3–4 level.
  - Prioritaskan `ConstraintLayout` untuk layout kompleks dan gunakan `<merge>` atau `<ViewStub>` untuk komponen kondisional.
- **RecyclerView**:
  - Dilarang memanggil `notifyDataSetChanged()`.
  - Wajib menggunakan `ListAdapter` dengan `DiffUtil.ItemCallback` (atau `AsyncListDiffer`).
  - Set `setHasFixedSize(true)` jika ukuran `RecyclerView` tidak dipengaruhi konten item.

## Langkah Audit & Verifikasi
1. Periksa semua `LazyColumn`/`LazyRow` untuk memastikan keberadaan `key` dan `contentType`.
2. Periksa pembacaan `LazyListState` atau `ScrollState` langsung di body Composable dan bungkus dengan `derivedStateOf`.
3. Jika tersedia, aktifkan Compose Compiler Metrics (`-PcomposeCompilerReports=true`) untuk mendeteksi Composable yang *skippable=false* atau parameter *unstable*.
4. Pastikan tidak ada perubahan yang melanggar arsitektur (rujuk `android-architecture-guard`).
