---
name: android-kotlin-development
description: Build, debug, refactor, or review native Android applications using Kotlin, Jetpack Compose, MVVM/MVI, Coroutines, Flow, Room, and Retrofit or Ktor. Use for Android app architecture, networking, local persistence, lifecycle, permissions, or testing; use mobile-android-design for Material Design 3 visual tokens and adaptive layouts, mobile-flutter-dev for Flutter, and ios-developer for Swift/SwiftUI.
---

# Android Kotlin Development

Build maintainable, type-safe native Android applications aligned with the project's Gradle setup, architecture, minimum SDK, and modern Jetpack conventions.

## Inspect First

Before writing code, inspect:

- `gradle/libs.versions.toml`, `build.gradle.kts` (app and root), `minSdk` / `targetSdk`, Kotlin version, and Compose BOM
- Existing DI setup (Hilt, Koin, or manual), networking client (Retrofit/OkHttp or Ktor), and persistence (Room, DataStore)
- Package structure (feature-first vs layer-first), navigation library, and existing test setup (JUnit, Turbine, Compose UI tests)
- Verify current Jetpack, Kotlin, and AGP APIs against the project's installed versions rather than assuming older XML/View patterns.

## Core Principles & Workflow

1. **Unidirectional Data Flow (UDF):** Model screen state as an immutable `UiState` data class or sealed interface exposed via `StateFlow`. Collect with `collectAsStateWithLifecycle()` in Compose.
2. **Thin Composables, Testable ViewModels:** Keep `@Composable` functions stateless where possible (`state` down, `onEvent` lambdas up). Keep business logic and repository calls in `ViewModel` or domain use cases.
3. **Structured Concurrency:** Use `viewModelScope` and `repeatOnLifecycle` for UI collection; dispatch blocking I/O to `Dispatchers.IO` inside repositories/data sources and make `suspend` functions main-safe.
4. **Resilient Networking & Persistence:** Map HTTP/serialization errors into typed domain failures (`Result` or sealed `AppError`). Treat Room or DataStore as the single source of truth when offline support is needed.
5. **Lifecycle, Permissions & Security:** Never hold `Context` or `Activity` references in ViewModels. Store tokens in EncryptedSharedPreferences/Keystore-backed storage, request runtime permissions contextually, and handle denied/restricted states.

See [compose-mvvm-patterns.md](references/compose-mvvm-patterns.md) for reference ViewModel, Repository, Room, and Compose state-hoisting patterns.

## Verification Checklist

- [ ] `./gradlew testDebugUnitTest` and `./gradlew lint` (or project-configured ktlint/detekt) pass without errors
- [ ] All screen states covered: loading, content, empty, error with retry, and configuration change / process death where relevant
- [ ] No blocking I/O on the main thread; `StateFlow` collected lifecycle-safely
- [ ] Compose previews compile and interactive elements have accessibility `contentDescription` / semantics

## Reference

Adapted for this repository's standards with reference to community Android Kotlin patterns (`aj-geddes/android-kotlin-development`).
