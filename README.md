# OverGuide

An unofficial Overwatch guide for Android. Browse heroes with their profile, abilities (with video) and story, plus maps and patch notes. The interface is in Portuguese.

**Status:** not currently available on Google Play. The source code is the reference for how the app works today.

OverGuide uses the classic View system: Fragments, XML layouts, ViewBinding and `LiveData`. Its sibling project, [ValoGuide](https://github.com/marlonsantini/ValoGuide), started with the same structure and moved to Jetpack Compose in 2026. Comparing the two shows the same feature-based layout on both UI toolkits.

## How a screen gets its data

The hero list shows the flow used by every screen:

1. [`HeroesFragment`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesFragment.kt) checks for a network connection, starts observing the ViewModel with `viewLifecycleOwner`, and calls `getHeroes()`.
2. [`HeroesViewModel`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesViewModel.kt) launches a coroutine in `viewModelScope` and asks the repository for the list.
3. [`HeroesRepository`](app/src/main/java/fingerfire/com/overguide/features/heroes/data/repository/HeroesRepository.kt) calls the Retrofit service [`OwApi`](app/src/main/java/fingerfire/com/overguide/api/OwApi.kt).
4. The ViewModel posts a [`HeroesViewState`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/viewstate/HeroesViewState.kt), a `data class` with the list and a `failure` flag.
5. The Fragment renders the list in a two-column `RecyclerView`, or shows an error dialog.

Tapping a hero navigates to [`HeroesDetailFragment`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesDetailFragment.kt) with the hero id, passed with Safe Args. The detail screen loads that hero and splits it into three tabs in a `ViewPager2`: profile, abilities and story. The abilities tab plays each ability video with Media3 ExoPlayer and releases the player in `onDestroy`.

## Architecture

A single `:app` module organised by feature. Each feature has a data layer (repository and API responses), a Koin module and a UI layer with Fragments, adapters, ViewModels and view states. There is no separate domain layer: the ViewModels call the repositories directly.

```
app/src/main/java/fingerfire/com/overguide/
├── api/            OwApi: the Retrofit service
├── network/        Retrofit and OkHttp setup (Gson converter)
├── di/             app-wide Koin modules
├── extensions/     connectivity check, error dialog and AdMob banner helpers
└── features/
    ├── heroes/     data/ (repository, responses) · di/ · ui/ (Fragments, adapters, ViewModels, view states)
    ├── maps/       same structure
    └── patchs/     same structure (patch notes)
```

[`MainActivity`](app/src/main/java/fingerfire/com/overguide/MainActivity.kt) hosts a `NavHostFragment` with a bottom navigation bar for heroes, maps and patch notes. The bar is hidden on detail screens. The navigation graphs are in `res/navigation`.

## Stack

| Area | Libraries |
| --- | --- |
| UI | Fragments, XML layouts, ViewBinding, RecyclerView, ViewPager2, Material Components |
| Navigation | Navigation component with Safe Args |
| State and async | AndroidX ViewModel, `LiveData`, Kotlin coroutines |
| Network | Retrofit, OkHttp, Gson |
| Dependency injection | Koin |
| Media and images | Media3 ExoPlayer, Coil |
| Other | Firebase Crashlytics and Analytics, Google Mobile Ads SDK |
| Build | Gradle 8.9, Android Gradle Plugin 8.7, Kotlin 1.8.0, Java 17 |
| Platform | minSdk 26, targetSdk 33 |

## Running locally

The app talks to a REST API that is not part of this repository. It reads the API address at build time from `local.properties`:

```properties
BASE_URL=https://your-api.example/
```

The service must answer `GET /heroes`, `GET /heroes/{id}`, `GET /maps` and `GET /patchs` with the JSON shapes in the `data/response` packages.

The build script also defines a release signing configuration that reads `storeFile`, `storePassword`, `keyAlias` and `keyPassword` as Gradle properties. Gradle evaluates it for every build, so define these four properties (for example in your user-level `gradle.properties`) before building, even for debug.

Then open the project in a recent Android Studio with JDK 17 and run the `app` configuration.

## Tests

The project has only the template tests created with the project (`ExampleUnitTest` and `ExampleInstrumentedTest`). There are no tests for the ViewModels, repositories or Fragments yet.

## Legal

OverGuide is a fan project. It is not affiliated with or endorsed by Blizzard Entertainment. Overwatch is a trademark of Blizzard Entertainment, Inc.
