---
name: android-architecture-guard
description: >-
  Enforces MVVM + Clean Architecture boundaries, Unidirectional Data Flow (UDF),
  proper Hilt/Koin DI scoping, strict string resource extraction (with UiText or
  domain error/state mapping outside presentation), and zero non-null assertions (!!).
  Use whenever creating, refactoring, reviewing, or optimizing Android Kotlin Native
  features to prevent architectural shortcuts and NullPointerException crashes.
---

# Android Architecture Guard (MVVM + Clean Architecture)

Skill ini menjaga konsistensi arsitektur di seluruh proyek Android Kotlin Native agar optimasi atau penambahan fitur tidak melanggar batas layer maupun memicu crash di produksi.

## 1. Batas Layer Clean Architecture & MVVM/MVI
- **Arah Dependensi Wajib**: `presentation` -> `domain` <- `data`.
- **Layer `domain`**:
  - Murni Kotlin (dilarang import `android.*`, `androidx.*`, `R.string`, atau library UI/DB/Network).
  - Berisi Entity/Model domain, Repository interface, dan UseCase.
- **Layer `presentation`**:
  - Hanya berkomunikasi dengan `domain` (UseCase / Repository interface), **dilarang** mengakses Room DAO, Retrofit Service, atau DataStore secara langsung dari UI maupun `ViewModel`.
  - Terapkan **Unidirectional Data Flow (UDF)**: UI hanya mengirim event ke `ViewModel` dan merender immutable `StateFlow<UiState>`.
- **Layer `data`**:
  - Mengimplementasikan interface Repository dari `domain`, menangani DTO/Entity mapping ke model domain, serta menangani sumber data lokal & remote.

## 2. Dependency Injection Scoping (Hilt / Koin)
- Dilarang menandai semua class sebagai `@Singleton` / `single`.
- Gunakan scope terkecil yang sesuai:
  - `@Singleton` / `single`: HTTP client, Room database, DataStore, stateless repository.
  - `@ViewModelScoped` / `viewModel`: UseCase atau helper yang terikat lifecycle layar.
  - Unscoped (default / `factory`): Mapper, validator, UseCase ringan tanpa state.

## 3. Manajemen String Resource & Lokalisasi
- **Di Layer `presentation` (Compose / View)**:
  - Dilarang hardcode string yang ditampilkan ke pengguna.
  - Ekstrak semua teks ke `res/values/strings.xml` dan gunakan `stringResource(R.string.key)` atau `getString(R.string.key)`.
- **Di Luar Layer `presentation` (`domain` / `data`)**:
  - Dilarang menyuntikkan `Context` hanya untuk mengambil string dan dilarang mengembalikan pesan error/status hardcoded dalam bentuk `String` mentah.
  - Kembalikan **domain error / state terstruktur** (`sealed interface`) lalu petakan ke `UiText` / `@StringRes` di layer `presentation`:

```kotlin
// Layer domain (pure Kotlin)
sealed interface AuthError {
    data object InvalidCredentials : AuthError
    data object NetworkUnavailable : AuthError
    data class RateLimited(val retryAfterSeconds: Int) : AuthError
}

// Layer presentation
sealed interface UiText {
    data class StringResource(
        @StringRes val resId: Int,
        val args: List<Any> = emptyList()
    ) : UiText
    data class DynamicString(val value: String) : UiText // Hanya untuk data dinamis dari server (mis. nama user)
}

fun AuthError.toUiText(): UiText = when (this) {
    AuthError.InvalidCredentials -> UiText.StringResource(R.string.error_invalid_credentials)
    AuthError.NetworkUnavailable -> UiText.StringResource(R.string.error_network_unavailable)
    is AuthError.RateLimited -> UiText.StringResource(R.string.error_rate_limited, listOf(retryAfterSeconds))
}
```

## 4. Strict Null-Safety (Larangan `!!`)
- **Dilarang keras** menggunakan operator non-null asserted (`!!`) di production code untuk mencegah `NullPointerException` / force close.
- **Alternatif wajib**:
  - Safe call & Elvis: `val name = user?.name.orEmpty()`
  - Guard return: `val item = selectedItem ?: return`
  - Scoped handling: `token?.let { authenticate(it) }`
  - Desain model domain non-nullable dengan nilai default saat mapping dari DTO di layer `data`.

## Checklist Audit & Verifikasi
1. Pastikan tidak ada pemanggilan DAO/API langsung di Composable, Activity, Fragment, atau ViewModel.
2. Cari penggunaan `!!` di modul produksi dan ganti seluruhnya dengan penanganan null yang aman.
3. Cari string literal pada `Text(...)`, `Toast`, `Snackbar`, dan pesan error di `domain`/`data`; ekstrak ke `strings.xml` atau ubah menjadi sealed error/state.
4. Verifikasi kompilasi dan test: `./gradlew testDebugUnitTest`.
