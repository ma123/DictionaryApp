# Dictionary App

A simple English dictionary for Android. Type a word to get its phonetic spelling, parts of speech, definitions, and example sentences. Words you have looked up are cached on the device and still show when you are offline.

Data comes from the free [Free Dictionary API](https://dictionaryapi.dev). No API key is required.

## Features

- **Search as you type**, with a 500 ms debounce so the API is not called on every keystroke.
- **Word details**: the word, its phonetic spelling, and each meaning grouped by part of speech, with numbered definitions and examples where available.
- **Offline cache**: results are stored in a Room database. Cached results appear immediately, then are refreshed from the network.
- **Clear errors** in a snackbar when the server cannot be reached or something goes wrong, while still showing any cached result.

## Tech stack

| Area | Library |
| --- | --- |
| UI | Jetpack Compose, Material 3 |
| Architecture | MVVM, clean architecture with a use case, feature-based packages |
| Dependency injection | Hilt |
| Networking | Retrofit, OkHttp, Gson |
| Local storage | Room with type converters (meanings stored as JSON) |
| Async | Kotlin coroutines and Flow |

## Project structure

```text
app/src/main/java/com/example/dictionaryapp/
├── core/util/                Resource wrapper (Success / Error / Loading)
└── feature_dictionary/
    ├── data/
    │   ├── local/            Room database, WordInfoDao, entity, converters
    │   ├── remote/           Retrofit DictionaryApi and DTOs
    │   ├── repository/       WordInfoRepositoryImpl: cache, then network
    │   └── util/             JSON parser for the Room converters
    ├── di/                   Hilt WordInfoModule
    ├── domain/
    │   ├── model/            WordInfo, Meaning, Definition
    │   ├── repository/       WordInfoRepository interface
    │   └── use_case/         GetWordInfo
    └── presentation/         ViewModel, state, and WordInfoItem
```

The API call is a single endpoint:

```text
GET https://api.dictionaryapi.dev/api/v2/entries/en/{word}
```

## Getting started

### Requirements

- Android Studio (Hedgehog or newer recommended)
- JDK 17
- An Android device or emulator with Android 8.0 (API 26) or newer

### Build and run

Open the project in Android Studio and press **Run**, or from the command line:

```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Notes

- Only English is supported, because the app calls the `/en/` endpoint.
- Dependencies date from 2023 (Compose BOM 2023.03, compile SDK 33). Android Studio may suggest upgrades; the project builds as is with JDK 17.

This is a learning project that demonstrates the cache-then-network pattern with Room and Flow in a Compose app.
