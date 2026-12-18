# OverGuide

An unofficial Overwatch guide for Android. Browse heroes with their profile, abilities (with video) and story, plus maps and patch notes. The interface is in Portuguese.

**Status:** not currently available on Google Play. The source code is the reference for how the app works today.

OverGuide uses the classic View system: Fragments, XML layouts, ViewBinding and `LiveData`. Its sibling project, [ValoGuide](https://github.com/marlonsantini/ValoGuide), started with the same structure and moved to Jetpack Compose in 2026. Comparing the two shows the same feature-based layout on both UI toolkits.

## How a screen gets its data

The hero list illustrates the request and state management pattern used by the list screens (heroes, maps and patch notes):

1. [`HeroesFragment`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesFragment.kt) checks for a network connection, starts observing the ViewModel with `viewLifecycleOwner`, and calls `getHeroes()`.
2. [`HeroesViewModel`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesViewModel.kt) launches a coroutine in `viewModelScope` and asks the repository for the list.
3. [`HeroesRepository`](app/src/main/java/fingerfire/com/overguide/features/heroes/data/repository/HeroesRepository.kt) calls the Retrofit service [`OwApi`](app/src/main/java/fingerfire/com/overguide/api/OwApi.kt).
4. When the response is successful, the ViewModel posts a [`HeroesViewState`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/viewstate/HeroesViewState.kt), a `data class` with the list and a `failure` flag.
5. The Fragment renders the list in a two-column `RecyclerView`, or shows an error dialog when the state has `failure` set.

Tapping a hero navigates to [`HeroesDetailFragment`](app/src/main/java/fingerfire/com/overguide/features/heroes/ui/HeroesDetailFragment.kt) with the hero id, passed with Safe Args. The detail screen loads that hero and splits it into three tabs in a `ViewPager2`: profile, abilities and story. The abilities tab plays each ability video with Media3 ExoPlayer and releases the player in `onDestroy`.

### Responses and errors

The list and detail requests are declared differently in `OwApi`:

- **List requests** (`/heroes`, `/maps`, `/patchs`) return Retrofit's `Response<T>`, so the ViewModel receives the HTTP status as data and decides what to post.
- **The detail request** (`heroes/{id}`) returns the model directly, so there is no `Response` object to inspect in the ViewModel.

What can fail falls into three categories.

**HTTP errors.** The server answers with a failure status.

- In the list ViewModels the condition is: if `isSuccessful` and `body() != null`, post the list; otherwise, if `errorBody() != null`, post `failure = true`. When neither check passes, no state is posted. A `null` body on a successful response is one example. An empty error body is not the same as a `null` reference, so an empty body may still lead to `failure = true`.
- In the detail screen Retrofit raises the HTTP error as an `HttpException` from the suspend call. `HeroesDetailViewModel` does not catch it, and its `LiveData` has no failure state.

**Transport errors.** The response does not arrive, for example a lost connection or a timeout. The suspend call throws an exception in both the list and the detail form, and no ViewModel catches it yet. The list Fragments check connectivity before the first request. That covers opening a screen offline, but not a connection lost during the request.

**Deserialization errors.** The response arrives, but its JSON is invalid or does not match the models in `data/response`. The Gson converter runs as part of the call, so the failure also surfaces as an exception from the suspend call, and it is not caught either.

None of the ViewModels handle transport or deserialization errors yet, and the detail screen does not handle HTTP errors.

## Architecture

A single `:app` module organised by feature. Each feature has a data layer (repository and API responses), Koin modules and a UI layer with Fragments, adapters, ViewModels and view states. There is no separate domain layer: the ViewModels call the repositories directly.

The source code is in [`app/src/main/java/fingerfire/com/overguide`](app/src/main/java/fingerfire/com/overguide):

```
overguide/
├── api/
├── network/
├── di/
├── extensions/
└── features/
    ├── heroes/
    │   ├── data/
    │   ├── di/
    │   └── ui/
    ├── maps/
    └── patchs/
```

- `api/`: `OwApi`, the Retrofit service.
- `network/`: Retrofit and OkHttp setup, with the Gson converter.
- `di/`: app-wide Koin modules.
- `extensions/`: the connectivity check, the error dialog and the AdMob banner helper.
- `features/`: one package per feature (heroes, maps, patch notes), each with the same three parts:
  - `data/`: the repository and the API response models;
  - `di/`: the feature's Koin modules;
  - `ui/`: Fragments, RecyclerView adapters, ViewModels and view states.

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
BASE_URL=https://example.org/
```

The service must answer `GET /heroes`, `GET /heroes/{id}`, `GET /maps` and `GET /patchs` with the JSON shapes in the `data/response` packages.

The build script also defines a release signing configuration that reads `storeFile`, `storePassword`, `keyAlias` and `keyPassword` as Gradle properties. Gradle configures this block for every build type, so expect to define these four properties (for example in your user-level `gradle.properties`) even for a debug build.

Then open the project in a recent Android Studio with JDK 17 and run the `app` configuration.

## Tests

The project has only the template tests created with the project (`ExampleUnitTest` and `ExampleInstrumentedTest`). There are no tests for the ViewModels, repositories or Fragments yet.

## Legal

OverGuide is a fan project. It is not affiliated with or endorsed by Blizzard Entertainment. Overwatch is a trademark of Blizzard Entertainment, Inc.
