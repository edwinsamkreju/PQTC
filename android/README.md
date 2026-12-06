# Android Workspace

The Android application source is the official Telegram Android client checked out as a Git submodule at ../upstream/telegram-android.

PQTC will reuse this application's UI and lifecycle. This directory is reserved for PQTC-owned Android integration modules, build notes and helper code that should remain outside the upstream submodule. No standalone Compose app is planned.

Initial build command, from the repository root:

    cd upstream/telegram-android
    ./gradlew tasks

Build the unmodified upstream baseline first. See docs/BUILD_AND_SETUP.md and docs/TELEGRAM_INTEGRATION.md.

This directory is a scaffold only; it does not yet contain an installable PQTC APK or a completed integration module.
