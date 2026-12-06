# Android Build and Developer Setup

## 1. Prerequisites from the pinned Telegram Android upstream

The upstream README at the recorded pin lists:
- Android Studio 2025.1.4
- Android SDK 36
- Android NDK 27.2.12479018

The pinned upstream Gradle wrapper uses Gradle 9.9.2. The top-level build file declares Android Gradle Plugin 9.5.2 and Kotlin Gradle plugin 2.2.10. These versions are recorded from the pinned source and may change when the pin is updated.

Use the exact versions required by the checked-out upstream tree. Do not independently upgrade Gradle, Android Gradle Plugin, Kotlin or NDK while establishing the baseline.

## 2. Clone all sources

    git clone --recurse-submodules https://github.com/edwinsamkreju/PQTC.git
    cd PQTC
    git submodule status --recursive

The Telegram Android repository itself has many nested submodules. Recursive checkout is required.

## 3. Build the unmodified upstream baseline first

    cd upstream/telegram-android
    ./gradlew tasks

Open the upstream/telegram-android directory in Android Studio as described by Telegram's compilation guide. Build the desired upstream debug variant before applying PQTC changes. Record the exact variant, SDK/NDK versions, commit and output in PROGRESS.md.

## 4. Application-specific configuration

Telegram's upstream README requires each developer to obtain their own API ID. Follow https://core.telegram.org/api/obtaining_api_id.

Also configure PQTC-owned values where required:
- application ID/package name and display name;
- app-specific API ID/hash;
- Firebase project and google-services.json, only if the selected build variant requires it;
- release signing keystore and passwords;
- crash reporting, push and store identifiers, if enabled.

Do not reuse or ship the upstream release keystore, sample credentials, upstream BuildVars.java values or upstream google-services.json. Keep local configuration out of Git. Use a non-secret example file if a configuration template is needed.

## 5. Build sequence

1. Build the pinned upstream without changes.
2. Change only the application identity/configuration needed for a distinct unofficial app.
3. Rebuild and install on a test device.
4. Add a minimal no-op PQTC module/adapter with tests.
5. Verify normal Telegram functionality remains unchanged.
6. Only then begin secure-message integration.

## 6. Environment not yet verified

No local Android SDK, NDK, emulator/device build, APK installation or runtime integration has been completed from this session. A successful GitHub commit is not evidence that the Android app builds.
