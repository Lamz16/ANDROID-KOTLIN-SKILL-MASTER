---
name: android-error-resilience
description: >-
  Standardizes end-to-end error handling and network resilience across data, domain,
  and presentation layers in Android Kotlin Native apps. Enforces typed AppResult/AppError
  wrappers, HTTP/network exception mapping to domain errors (mapped to UiText in
  presentation), safe token refresh without infinite loops, CancellationException
  preservation, and retryable UI states. Use when building repositories, API clients,
  use cases, or ViewModel error handling.
---

# Android Error Handling & Network Resilience

Skill ini membakukan penanganan error dari layer `data` hingga `presentation` agar aplikasi tangguh terhadap gangguan jaringan, bebas silent failure, dan selalu menampilkan pesan terlokalisasi (`UiText` / `strings.xml`) tanpa melanggar Clean Architecture.

## 1. Typed Result & Domain Error (Anti Silent Failure & Anti Raw String)
- **Dilarang** mengembalikan `null` untuk menyembunyikan error atau mengembalikan pesan error mentah (`String`) dari layer `data`/`domain`.
- Gunakan wrapper hasil bertipe tegas di layer `domain` (pure Kotlin):

```kotlin
// Layer domain (pure Kotlin)
sealed interface AppResult<out T, out E : AppError> {
    data class Success<out T>(val data: T) : AppResult<T, Nothing>
    data class Error<out E : AppError>(val error: E) : AppResult<Nothing, E>
}

sealed interface AppError {
    sealed interface Network : AppError {
        data object NoInternet : Network
        data object Timeout : Network
        data object Unauthorized : Network
        data object Forbidden : Network
        data object NotFound : Network
        data object ServerError : Network
        data object Serialization : Network
        data class Unknown(val code: Int? = null) : Network
    }

    sealed interface Local : AppError {
        data object DiskFull : Local
        data object NotFound : Local
        data object Corrupted : Local
    }
}
```

- Di layer `presentation`, petakan `AppError` menjadi `UiText.StringResource(R.string.xxx)` (selaras dengan `android-architecture-guard`) — **jangan** menampilkan `exception.message` mentah langsung ke pengguna.

## 2. Safe Network & Exception Mapping di Layer `data`
- Bungkus pemanggilan Retrofit/Ktor dalam helper `safeApiCall` agar seluruh exception jaringan dipetakan secara konsisten:
  - `UnknownHostException` / `ConnectException` -> `AppError.Network.NoInternet`
  - `SocketTimeoutException` -> `AppError.Network.Timeout`
  - `SerializationException` / `JsonDataException` -> `AppError.Network.Serialization`
  - HTTP `401` -> `Unauthorized`, `403` -> `Forbidden`, `404` -> `NotFound`, `500..599` -> `ServerError`.
- **Wajib Lestarikan `CancellationException`**:
  - Di dalam setiap blok `catch (e: Exception)` pada fungsi `suspend`, **wajib** lempar ulang `CancellationException` agar structured concurrency Coroutines tidak rusak:

```kotlin
suspend inline fun <T> safeApiCall(
    crossinline block: suspend () -> T
): AppResult<T, AppError.Network> = try {
    AppResult.Success(block())
} catch (e: CancellationException) {
    throw e
} catch (e: SocketTimeoutException) {
    AppResult.Error(AppError.Network.Timeout)
} catch (e: IOException) {
    AppResult.Error(AppError.Network.NoInternet)
} catch (e: HttpException) {
    AppResult.Error(e.code().toNetworkError())
} catch (e: Exception) {
    AppResult.Error(AppError.Network.Unknown())
}
```

- **Larangan `catch` Kosong**: Dilarang menulis `catch (e: Exception) {}` tanpa alasan terdokumentasi atau pelaporan error.

## 3. Token Refresh & Retry Safety
- Untuk refresh token pada HTTP `401`, gunakan OkHttp `Authenticator` (atau Ktor `Auth` plugin) dengan:
  - **Sinkronisasi / Mutex** agar beberapa request paralel yang sama-sama mendapat `401` hanya memicu **1 kali** refresh token.
  - **Batas retry maksimum** (mis. cek jumlah `priorResponse` >= 2 -> berhenti & trigger session expired/logout) untuk mencegah **infinite loop**.
- Terapkan retry hanya untuk operasi **idempotent** (`GET`, atau endpoint dengan idempotency key) menggunakan exponential backoff; **jangan** auto-retry `POST` transaksi/pembayaran tanpa idempotency key.

## 4. Resilience di Layer `presentation`
- Setiap `UiState` yang memuat data asinkron wajib menyediakan jalur pemulihan yang jelas:
  - State `Loading`, `Content`, `Empty`, dan `Error(message: UiText, canRetry: Boolean)`.
  - Jika data cache lokal sudah ada (offline-first), tampilkan data cache + banner/snackbar non-blocking alih-alih mengganti seluruh layar dengan layar error penuh.

## Checklist Audit & Verifikasi
1. Cari semua blok `catch` di modul `data`/`domain`/`presentation`: pastikan tidak ada `catch` kosong dan semua fungsi `suspend` melempar ulang `CancellationException`.
2. Pastikan tidak ada `e.message` atau pesan error hardcoded yang ditampilkan langsung ke UI.
3. Periksa mekanisme refresh token untuk memastikan ada batas retry (anti infinite loop) dan proteksi race condition.
4. Jalankan unit test mapping error & retry: `./gradlew testDebugUnitTest`.
