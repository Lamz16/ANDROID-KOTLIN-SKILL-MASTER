---
name: memory-concurrency-auditor
description: >-
  Audits Android Kotlin code for memory leaks, lifecycle misuse, and Kotlin
  Coroutines/Flow concurrency bugs. Use when fixing leaks, ANRs, Main thread
  blocking, duplicate Flow collectors, ViewBinding leaks, or unsafe CoroutineScopes.
---

# Memory & Concurrency Auditor

Skill ini mendeteksi dan memperbaiki kebocoran memori (memory leak), pemblokiran Main thread (ANR), serta kesalahan lifecycle pada Kotlin Coroutines & Flow.

## 1. Manajemen Memori & Lifecycle
- **Larangan Referensi UI di Scope Panjang**:
  - **Dilarang keras** menyimpan referensi `Activity`, `Fragment`, `View`, atau `Context` (selain `applicationContext`) di `object`, `companion object`, `@Singleton`, atau `ViewModel`.
- **ViewBinding Cleanup (Fragment)**:
  - Di Fragment berbasis View, gunakan backing property nullable `_binding` dan wajib set `_binding = null` di `onDestroyView()`. Gunakan safe call atau getter aman tanpa `!!` yang rawan crash di luar siklus view.
- **Cleanup Listener & Callback**:
  - Setiap `BroadcastReceiver`, `LocationCallback`, `SensorEventListener`, `OnGlobalLayoutListener`, atau `NetworkCallback` yang didaftarkan di `onStart`/`onResume`/`DisposableEffect` wajib di-unregister pada pasangan lifecycle-nya (`onStop`/`onPause`/`onDispose`).

## 2. Coroutines & Flow Best Practices
- **Dispatcher yang Tepat**:
  - Main thread hanya untuk update UI.
  - Operasi I/O (network, Room, file, DataStore) wajib berjalan di `Dispatchers.IO`.
  - Komputasi berat (parsing besar, sorting list besar, enkripsi, manipulasi bitmap) wajib berjalan di `Dispatchers.Default`.
  - Inject `CoroutineDispatcher` (jangan hardcode `Dispatchers.IO` di dalam Repository/UseCase agar mudah di-unit test).
- **Lifecycle-Aware Collection**:
  - Di **Jetpack Compose**: Wajib gunakan `collectAsStateWithLifecycle()` (bukan `collectAsState()`).
  - Di **Activity / Fragment**: Wajib gunakan `viewLifecycleOwner.lifecycleScope.launch { viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) { ... } }`.
  - Di **ViewModel**: Wajib gunakan `viewModelScope`; dilarang menggunakan `GlobalScope` atau `CoroutineScope(Dispatchers.IO)` yang tidak terkelola.
- **Cegah Collector Ganda & Kebocoran StateFlow**:
  - Jangan memanggil `collect` di dalam fungsi yang dipanggil berulang (seperti `onResume()`, `onBindViewHolder()`, atau langsung di body `@Composable` tanpa `LaunchedEffect`).
  - Konversi cold `Flow` di `ViewModel` menjadi `StateFlow` menggunakan `.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initialState)`.
- **Structured Concurrency**:
  - Jangan menelan `CancellationException` di dalam blok `catch (e: Exception)`; selalu lempar ulang (`if (e is CancellationException) throw e`).

## Checklist Audit & Verifikasi
1. Cari `GlobalScope`, `runBlocking` di kode produksi, dan `collectAsState(` tanpa `WithLifecycle`.
2. Periksa semua `object` / `@Singleton` untuk memastikan tidak menahan referensi `Activity`/`Fragment`/`View`.
3. Pastikan setiap `catch (e: Exception)` di dalam `suspend` function tidak membungkam `CancellationException`.
4. Jalankan unit test coroutine: `./gradlew testDebugUnitTest`.
