# PQTC — Post-Quantum Telegram Client

**Android-first, unofficial Telegram-compatible client with an application-layer post-quantum end-to-end encryption design.**

PQTC reuses the existing Telegram Android client UI and adapts its messaging flows. The project does **not** plan to recreate the Telegram chat interface from scratch. PQTC-specific cryptography and policy will be integrated below the existing UI, at the message and attachment boundaries, while preserving Telegram account, delivery and media-routing compatibility where technically possible.

> **Status:** Early engineering scaffold. This repository currently contains project documentation and a pinned upstream source checkout reference. It does not yet contain a working PQTC application, an implemented cryptographic protocol, or a security-audited implementation.

## Repository layout

- `upstream/telegram-android/` — official Telegram Android source as a pinned Git submodule.
- `docs/` — architecture, integration, threat model, licensing and build notes.
- `patches/telegram-android/` — tracked PQTC changes intended to apply to the upstream Android checkout.
- `protocol/` — protocol specifications and test vectors (to be added before implementation).
- `WORK_CHECKLIST.md` — engineering checklist.
- `PROGRESS.md` — append-only project progress log.

TDLib is already included by the Telegram Android project as the `TMessagesProj/jni/td` submodule. PQTC will use that exact upstream-pinned revision rather than adding a second independent TDLib checkout.

## Getting the source

Clone PQTC and its nested upstream submodules:

```bash
git clone --recurse-submodules https://github.com/edwinsamkreju/PQTC.git
cd PQTC
git submodule status --recursive
```

The Telegram Android checkout is pinned to upstream commit `7606ec2c479e52973bb7f6bee76ce30dfa925370` (upstream `master`, observed 2026-12-04). See [docs/UPSTREAMS.md](docs/UPSTREAMS.md) for exact provenance and update policy.

## Android build

Follow [docs/BUILD_AND_SETUP.md](docs/BUILD_AND_SETUP.md) and the upstream [Telegram Android compilation guide](https://github.com/TelegramMessenger/Telegram-Android#compilation-guide). Build from:

```bash
cd upstream/telegram-android
./gradlew tasks
```

Do not copy Telegram's sample/reproducible-build credentials, `BuildVars.java` values, `google-services.json`, or release keystores into PQTC. Register a separate Telegram API application and supply your own local build configuration. Never commit secrets.

## Security status

PQTC is not yet safe to use for confidential communication. Do not enter real sensitive conversations or treat the design documents as a verified security claim. The cryptographic protocol, key lifecycle, multi-device recovery model and downgrade behavior must be specified, independently reviewed and tested before any security claim or production release.

Read [SECURITY.md](SECURITY.md) and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

## Important upstream and branding notices

PQTC is an independent, unofficial project and is not affiliated with, endorsed by, or supported by Telegram. Do not present PQTC as the official Telegram app or use Telegram's official name, logo or trade dress as PQTC branding. Telegram's upstream README asks third-party developers to obtain their own API ID, make the unofficial status clear, avoid the standard Telegram logo, study its security guidance and publish their code in accordance with the applicable licenses.

The Telegram Android repository is GPL-2.0; individual upstream files and bundled/submodule components may have their own notices and licenses. Review [docs/LICENSING.md](docs/LICENSING.md) before redistribution.

## Current project priorities

1. Reproduce and document a clean upstream Android build.
2. Establish the legally compliant PQTC fork/patch workflow and app identity.
3. Define a formal, reviewed protocol and threat model before writing custom cryptographic code.
4. Integrate a reviewed post-quantum secure-messaging engine beneath the existing Telegram UI.
5. Prove interoperability and security properties with two test devices before a public release.

See [WORK_CHECKLIST.md](WORK_CHECKLIST.md) and [PROGRESS.md](PROGRESS.md).
