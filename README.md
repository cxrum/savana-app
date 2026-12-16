# Savana

Android client for music track analysis and recommendations.

## Features

- Sign-in and multi-step registration with avatar selection.
- Local MP3 selection and 30-second clip trimming for analysis.
- Radar chart of track audio features.
- Recommended tracks list with a built-in audio player.
- History of uploaded tracks.

## Architecture & DI

**Clean Architecture + MVVM** with unidirectional data flow (`StateFlow`, `LiveData`):

```text
View -> ViewModel -> UseCase -> Repository <- RepositoryImpl -> Local / API
```

- **UI:** Activity, Fragment, XML (ViewBinding), custom Views, Jetpack Compose; shared state via `activityViewModel`.
- **Domain:** Models, repository interfaces, UseCases.
- **Data:** Repository implementations, REST API, SharedPreferences.
- **DI (Koin):** 4 modules (local storage, authentication, registration, main). Repositories, UseCases, and DAOs are `single`; ViewModels are `viewModel`. Retrofit services are initialized via a separate `lazy` singleton.

## Tech Stack

- **Core:** Kotlin, Android SDK (API 29–35), Gradle (Kotlin DSL).
- **UI:** XML + ViewBinding, Jetpack Compose (Material 3), Navigation Component, ViewPager2, Shimmer.
- **Concurrency:** Coroutines, StateFlow, LiveData, ViewModel.
- **DI & Networking:** Koin, Retrofit 2, OkHttp, Gson.
- **Media & Graphics:** Media3 (ExoPlayer), MPAndroidChart, Coil.

## Known Issues (Leaky Abstractions)

- **Domain -> Data:** Remove direct `UserDao` usage from UseCases and move DTO mappers to the Data layer.
- **Domain -> UI/Android:** Remove `RadarEntry` (`MPAndroidChart`) and `Parcelable` from domain models.
- **Data -> DI:** Inject Retrofit services into repositories via Koin instead of a global singleton.
- **UI -> Data/Android:** Isolate `ByteArrayDataSource` and stop passing `Context` into ViewModel methods.

## Getting Started

1. Open the project in Android Studio.
2. Add the API URL to your local configuration:
   ```properties
   network.api.url="https://your-api-url.example/"
   ```
3. Run on a device or emulator (Java 11, Android 10+).
