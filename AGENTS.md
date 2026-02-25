# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **Audio Recorder**, a native Android app (Java + Kotlin) for recording, playing, and managing audio files. It is a single-module Gradle project with no backend services or Docker dependencies.

### Prerequisites (installed by update script)

- **JDK 17** (`openjdk-17-jdk`) — required by `compileOptions` in `app/build.gradle`
- **Android SDK** — platform 34, build-tools 34.0.0, platform-tools, cmdline-tools

### Environment variables

Set automatically in `~/.bashrc`:

- `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64`
- `ANDROID_HOME=/opt/android-sdk`
- `ANDROID_SDK_ROOT=/opt/android-sdk`

### Key commands

| Task | Command |
|------|---------|
| Build debug APK | `./gradlew assembleDebugConfigDebug` |
| Run lint | `./gradlew lintDebugConfigDebug` |
| Run unit tests | `./gradlew testDebugConfigDebugUnitTest` |
| Build release APK | `./gradlew assembleReleaseConfigRelease` |
| Clean | `./gradlew clean` |

### Build variants

Only two valid variant combos exist (others are filtered out in `app/build.gradle`):

- **debugConfig + debug** — development build (app ID: `com.dimowner.audiorecorder.debug`)
- **releaseConfig + release** — production build (app ID: `com.dimowner.audiorecorder`)

### Gotchas

- The project ships with JDK 21 in the base VM image but **requires JDK 17**. The update script installs JDK 17 and the `JAVA_HOME` env var in `~/.bashrc` selects it.
- `keystore.properties` references a release keystore path that doesn't exist in the repo; debug builds work fine with the included debug keystore. Release builds will fail without real signing credentials.
- Lint is configured with `abortOnError false`, so lint warnings do not fail the build.
- There are no instrumented (Android emulator) tests in this repo — only JVM-based unit tests under `app/src/test/`.
- This is a standalone Android app with no server/backend components. There are no services to start.
