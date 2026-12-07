---
name: network-battery-optimizer
description: >-
  Optimizes Android local database (Room), networking, pagination, and background
  work for battery and bandwidth efficiency. Enforces async Room queries, @Index
  usage, anti N+1 query patterns, Paging 3 for large datasets, and WorkManager with
  network/battery constraints instead of polling or long-running services.
  Use when designing or auditing Room DAOs, Repositories, sync logic, or background tasks.
---

# Network, Database & Battery Optimizer

Skill ini mengoptimalkan akses database lokal (Room), efisiensi jaringan, dan konsumsi baterai untuk pekerjaan latar belakang.

## 1. Room Database & Query Optimization
- **Wajib Asinkron**:
  - Semua operasi write/read satu kali harus berupa `suspend fun`, dan observasi data reaktif harus mengembalikan `Flow<T>`.
  - Dilarang mengaktifkan `.allowMainThreadQueries()` pada `Room.databaseBuilder`.
- **Indexing**:
  - Wajib tambahkan `@Index` pada kolom foreign key (`ForeignKey`) dan kolom yang sering dipakai pada klausa `WHERE`, `ORDER BY`, atau `JOIN`:
    ```kotlin
    @Entity(
        tableName = "transactions",
        indices = [Index(value = ["user_id"]), Index(value = ["created_at"])]
    )
    ```
- **Anti Pola N+1 Query**:
  - Dilarang melakukan query Room di dalam loop (`items.map { dao.getDetails(it.id) }`).
  - Gunakan SQL `JOIN`, `IN (:ids)`, atau anotasi Room `@Transaction` + `@Relation` dalam satu query terpadu.
- **Pagination untuk Dataset Besar**:
  - Untuk daftar yang berpotensi besar atau tak terbatas, wajib gunakan **Paging 3** (`PagingSource` / `RemoteMediator`) daripada memuat seluruh tabel ke memori sekaligus.

## 2. Efisiensi Jaringan
- Gunakan caching HTTP (`OkHttp` Cache / `ETag` / `If-Modified-Since`) dan offline-first Single Source of Truth (SSOT) bila memungkinkan.
- Hindari pemanggilan API berulang dalam interval singkat (gunakan debounce untuk search input dan deduplikasi request in-flight).

## 3. Background Work & Penghematan Baterai
- **Dilarang Polling atau Long-Running Background Service**:
  - Ganti loop `while (true) { delay(...) }` atau background `Service` berkepanjangan dengan **WorkManager** (`CoroutineWorker`).
- **Wajib Definisikan Constraints**:
  - Setiap `WorkRequest` untuk sinkronisasi periodik/berat harus menetapkan `Constraints` yang jelas serta `BackoffPolicy.EXPONENTIAL`:
    ```kotlin
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED) // atau UNMETERED untuk sync besar
        .setRequiresBatteryNotLow(true)
        .build()

    val syncRequest = PeriodicWorkRequestBuilder<SyncWorker>(6, TimeUnit.HOURS)
        .setConstraints(constraints)
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
        .build()
    ```
- Gunakan `ExistingPeriodicWorkPolicy.KEEP` atau `UPDATE` agar tidak mendaftarkan worker duplikat.

## Checklist Audit & Verifikasi
1. Periksa seluruh `@Dao` untuk memastikan tidak ada query sinkron non-`suspend`/non-`Flow` dan tidak ada query di dalam loop.
2. Periksa setiap `@Entity` yang memiliki `ForeignKey` atau filter query agar memiliki `@Index`.
3. Periksa seluruh background task agar menggunakan `WorkManager` dengan `Constraints` jaringan & baterai.
4. Jalankan unit/instrumentation test DAO & Worker: `./gradlew testDebugUnitTest`.
