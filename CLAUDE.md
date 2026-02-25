# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Squirrel is an Android application written in Kotlin. Package: `io.mothlight.squirrel`. Currently at scaffold stage — no activities or application logic implemented yet.

## Build Commands

```bash
./gradlew assembleDebug          # Build debug APK
./gradlew assembleRelease        # Build release APK
./gradlew test                   # Run local unit tests
./gradlew connectedAndroidTest   # Run instrumented tests (requires device/emulator)
./gradlew lint                   # Run Android lint
./gradlew clean                  # Clean build artifacts
```

Run a single test class:
```bash
./gradlew test --tests "io.mothlight.squirrel.ExampleUnitTest"
```

## Architecture

- **Single module**: `app`
- **Build system**: Gradle 9.2.1 with Kotlin DSL
- **Dependency versions**: Centralized in `gradle/libs.versions.toml`
- **SDK targets**: minSdk 29, targetSdk 36, compileSdk 36
- **JVM target**: Java 11 (toolchain uses Java 21)
- **Theme**: Material Components DayNight with dark mode variant

## Key Paths

- App source: `app/src/main/java/io/mothlight/squirrel/`
- Resources: `app/src/main/res/`
- Unit tests: `app/src/test/java/io/mothlight/squirrel/`
- Instrumented tests: `app/src/androidTest/java/io/mothlight/squirrel/`
- App manifest: `app/src/main/AndroidManifest.xml`
- Version catalog: `gradle/libs.versions.toml`
