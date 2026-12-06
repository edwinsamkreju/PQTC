# Upstream Repositories and Pinned Sources

This page records external repositories used by PQTC. Update pins deliberately and review upstream releases, security advisories and licenses before changing them.

## 1. Official Telegram Android client

- Canonical repository: https://github.com/TelegramMessenger/Telegram-Android
- Role: Android app base, existing UI, account and messaging integration points.
- Branch observed: master
- Pinned commit: 7606ec2c479e52973bb7f6bee76ce30dfa925370
- Commit date: 2026-12-04
- Commit message: update to 13.4.4 (7407)
- Commit signature: GitHub API reported it as unsigned at inspection time.
- Local path: upstream/telegram-android
- Integration: Git submodule; do not copy the large source tree into PQTC history.

Upstream README: https://github.com/TelegramMessenger/Telegram-Android/blob/master/README.md

The upstream README asks third-party app developers to obtain their own API ID, clearly state their app is unofficial, avoid Telegram's standard logo, follow Telegram's security guidance and publish their own code in accordance with the applicable licenses.

## 2. TDLib

- Canonical repository: https://github.com/tdlib/td
- Role: Telegram client library used by the Android project.
- Integration path in Telegram Android: TMessagesProj/jni/td
- Pinned TDLib commit from Telegram Android's current tree: 022d60202e446ad1287b9fb68e687c8a0760788b
- License notice inspected: Boost Software License 1.0 (LICENSE_1_0.txt).
- Integration: already nested inside the Telegram Android submodule. Do not add a second copy or independently float its version.

TDLib README: https://github.com/tdlib/td

TDLib documents native Java/JNI bindings, C++ APIs, encrypted local database support and asynchronous update delivery. Verify its actual use in the pinned Android tree before selecting PQTC call sites.

## 3. Other upstream components

Telegram Android's .gitmodules lists additional submodules, including media, WebRTC, BoringSSL, FFmpeg, libvpx, dav1d, Opus, Abseil, SQLite and Telegram-specific components. These are resolved by recursive submodule initialization. Each may carry its own license and build constraints.

PQTC will not introduce duplicate versions of these dependencies until an engineering need is demonstrated.

## 4. Refresh policy

1. Review upstream activity, tags/releases, commit ancestry and security advisories.
2. Inspect the upstream diff from the current pin.
3. Check submodule changes and all relevant licenses.
4. Rebuild the unmodified upstream baseline.
5. Reapply PQTC patches and run integration/security tests.
6. Update the Git submodule pointer and this document in a reviewed commit.
7. Append the change and validation result to PROGRESS.md.

Do not automatically follow upstream master in production builds.
