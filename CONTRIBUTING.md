# Contributing to FreeMovie Android

Thank you for helping improve FreeMovie Android!

## Development Setup

1. Install JDK 17 and Android SDK (compileSdk 36).
2. Build and test locally with Gradle:

```bash
./gradlew assembleMobileDebug testMobileDebugUnitTest :core:model:test --no-daemon
```

## Pull Request Guidelines

- Note: core updates are synced from `FreeMovieIR/freemovie-android-tv` via `sync-mobile.yml`.
- Keep PRs focused, include unit tests for logic changes, and never commit keystores or secrets.
