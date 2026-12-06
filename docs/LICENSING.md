# Licensing, Attribution and Branding

This is engineering guidance, not legal advice. Complete a file-by-file and dependency-by-dependency review before distributing an APK or source archive.

## Telegram Android

The inspected root LICENSE in TelegramMessenger/Telegram-Android is GNU General Public License version 2. Source headers describe Telegram Android as GPL v2 or later. Treat upstream-derived Android application code according to the notices on each file; retain copyright and license notices and verify individual file headers.

A modified/distributed derivative must satisfy applicable GPL obligations. Distribution requires the corresponding source and license notices to be made available under the applicable terms. Putting upstream code in a private repository or using a submodule does not remove derivative-work obligations.

## TDLib

The TDLib repository includes a Boost Software License 1.0 notice (LICENSE_1_0.txt). Preserve that notice when redistributing relevant TDLib source or binaries. Confirm exact licensing for the TDLib revision and any files incorporated in the Android build.

## Nested third-party projects

The Telegram Android repository uses numerous nested submodules and bundled libraries. Their licenses may differ. Generate a dependency inventory/SBOM and review each applicable license before release. Do not infer a single project-wide license for all files from the root LICENSE alone.

## PQTC-authored files

The project has not yet declared a final license for original PQTC code and documentation. Do not add an MIT/Apache/GPL root license until the maintainer has chosen a license compatible with the upstream-derived application and intended distribution model.

## Required product identity rules

The Telegram Android upstream README asks third-party app developers to:
- obtain a separate API ID for their application;
- not name their app Telegram or make its unofficial nature unmistakable;
- not use the standard Telegram paper-plane logo;
- follow Telegram's security guidelines;
- publish their own code in accordance with applicable licenses.

PQTC is not affiliated with Telegram. Use a PQTC-owned app name, application ID, icon, signing keys and service credentials. Do not copy upstream sample values or official app secrets into builds.

## Release gate

No public binary release until the project has a complete attribution inventory, dependency/license/SBOM review, correct source publication and notices, PQTC-owned application identity and signing material, and legal review of distribution obligations.
