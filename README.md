# Savana

Android-клієнт для аналізу музичних треків і підбору рекомендацій.

## Можливості

- Вхід та покрокова реєстрація з вибором аватара.
- Вибір локального MP3 і виділення 30-секундного фрагмента для аналізу.
- Радарна діаграма характеристик треку.
- Список рекомендованих треків із вбудованим аудіоплеєром.
- Історія завантажених композицій.

## Архітектура та DI

**Clean Architecture + MVVM** з односпрямованим потоком даних (`StateFlow`, `LiveData`):

```text
View -> ViewModel -> UseCase -> Repository <- RepositoryImpl -> Local / API
```

- **UI:** Activity, Fragment, XML (ViewBinding), кастомні View, Jetpack Compose; спільний стан через `activityViewModel`.
- **Domain:** моделі, інтерфейси репозиторіїв, UseCases.
- **Data:** реалізації репозиторіїв, REST API, SharedPreferences.
- **DI (Koin):** 4 модулі (локальне сховище, автентифікація, реєстрація, головний). Репозиторії, UseCases та DAO — `single`, ViewModel — `viewModel`. Retrofit-сервіси ініціалізуються окремим `lazy`-синглтоном.

## Технології

- **База:** Kotlin, Android SDK (API 29–35), Gradle (Kotlin DSL).
- **UI:** XML + ViewBinding, Jetpack Compose (Material 3), Navigation Component, ViewPager2, Shimmer.
- **Асинхронність:** Coroutines, StateFlow, LiveData, ViewModel.
- **DI та мережа:** Koin, Retrofit 2, OkHttp, Gson.
- **Медіа та графіка:** Media3 (ExoPlayer), MPAndroidChart, Coil.

## Що варто виправити (протікання абстракцій)

- **Domain -> Data:** прибрати пряме використання `UserDao` у UseCases і перенести мапери DTO у шар Data.
- **Domain -> UI/Android:** прибрати `RadarEntry` (`MPAndroidChart`) та `Parcelable` із доменних моделей.
- **Data -> DI:** передавати Retrofit-сервіси у репозиторії через Koin замість глобального синглтона.
- **UI -> Data/Android:** ізолювати `ByteArrayDataSource` та прибрати передачу `Context` у методи ViewModel.

## Запуск

1. Відкрийте проєкт в Android Studio.
2. Додайте в локальну конфігурацію адресу API:
   ```properties
   network.api.url="https://your-api-url.example/"
   ```
3. Запустіть на пристрої або емуляторі (Java 11, Android 10+).
