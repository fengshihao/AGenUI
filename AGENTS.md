# AGENTS.md

## Cursor Cloud specific instructions

### Overview

AGenUI is a cross-platform A2UI SDK with a shared C++ core engine and native renderers for iOS, Android, and HarmonyOS. On Linux-based Cloud Agent VMs, **only the Android platform can be built** (iOS requires macOS/Xcode, HarmonyOS requires DevEco Studio).

### Environment

- **JDK 17** installed at `/usr/lib/jvm/java-17-openjdk-amd64`
- **Android SDK** at `/opt/android-sdk` (platforms 34/35, build-tools 34.0.0, NDK 25.2.9519653, CMake 3.18.1)
- Environment variables (`ANDROID_HOME`, `JAVA_HOME`, `PATH`) are set in `~/.bashrc`
- `local.properties` files (pointing to the Android SDK) are **not** committed; the update script recreates them each session

### Building

Standard build commands are documented in the README. Key commands:

| Task | Command |
|---|---|
| SDK AAR (Release) | `./scripts/android/build.sh` |
| SDK AAR (Debug) | `./scripts/android/build.sh --debug` |
| Publish to local Maven | `./scripts/android/build.sh --publish-local` |
| Playground APK (Debug) | `cd playground/android && ./gradlew assembleDebug` |

### Gotchas

- The Playground's `gradle.properties` defaults to `agenui.sdk.source=true` (source mode), which compiles the SDK alongside the app. Set it to `false` to use a pre-built AAR from `app/libs/`.
- The Playground uses AGP 8.9.2 while the SDK uses AGP 8.4.2; both share the same Gradle 8.11.1 wrapper.
- There are **no unit tests** in the codebase currently (test directories exist but are empty). `./gradlew test` succeeds with `NO-SOURCE`.
- `./gradlew lint` has a pre-existing failure (`Map#getOrDefault` requires API 24 but minSdk is 21). This is not caused by environment setup.
- iOS and HarmonyOS builds cannot run on this VM. Only validate changes affecting those platforms via code review.
- The C++ core is compiled as part of the Android Gradle build via CMake; no separate C++ build step is needed.
- The `validate_a2ui.py` script under `skills/a2ui-generation/scripts/` requires only Python 3 (no extra pip dependencies).
