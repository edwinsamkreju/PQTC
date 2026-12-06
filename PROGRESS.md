# PQTC Progress Log

This file is append-only. Add a new dated section for each meaningful work session. Do not rewrite earlier entries; corrections must be recorded as later entries.

## 2026-12-06 — Repository verification and upstream selection

- Verified the connected GitHub account as edwinsamkreju.
- Verified edwinsamkreju/PQTC exists, uses the main default branch, and is currently PUBLIC.
- Identified the canonical official Android app source as TelegramMessenger/Telegram-Android.
- Inspected the upstream README, root GPL-2.0 license, Gradle settings/build files and compilation instructions.
- Recorded Telegram Android master commit: 7606ec2c479e52973bb7f6bee76ce30dfa925370 (commit date 2026-12-04; GitHub API reports it as unsigned).
- Confirmed Telegram Android includes TDLib at TMessagesProj/jni/td, pinned to 022d60202e446ad1287b9fb68e687c8a0760788b. No second TDLib checkout will be added.
- Inspected TDLib README and Boost Software License 1.0 notice.
- Added the initial project README and adopted the Android-first decision to reuse the existing Telegram Android UI.
- No PQTC application code, cryptographic protocol implementation, or security audit has been completed.

## 2026-12-06 — Initial repository scaffold

- Added project structure, upstream submodule metadata, build/setup notes, architecture and threat-model documents, licensing guidance, contribution/security policies, work checklist and this progress log.
- The Telegram Android source is referenced by a pinned submodule rather than copied into PQTC history; this preserves upstream provenance and avoids duplicating the large source tree.
- Build verification remains pending on a local Android development environment.


## 2026-12-06 — GitHub commit and tree verification

- Verified commit 0531a064c639ff8195f967a4d3f0ae6bcaef218a is the current main branch head.
- Verified the recursive repository tree contains the documentation scaffold and a Git submodule entry (mode 160000) at upstream/telegram-android.
- Verified the submodule entry points to the exact Telegram Android commit recorded above.
- Verified .gitmodules declares the canonical TelegramMessenger/Telegram-Android URL.
- The upstream source has not been copied into PQTC's own Git history; it will be fetched by Git when developers clone with --recurse-submodules.
- This session did not run Android Studio, Gradle, the Android NDK, an emulator or a physical-device build. Baseline build remains unverified.
