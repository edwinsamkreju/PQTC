# Contributing to PQTC

PQTC is an Android-first engineering project. Contributions must preserve upstream attribution, avoid weakening the secure-message boundary, and be reviewable.

## Before changing code

1. Read README.md, docs/ARCHITECTURE.md, docs/THREAT_MODEL.md and docs/LICENSING.md.
2. Check WORK_CHECKLIST.md and PROGRESS.md.
3. Keep upstream Telegram changes as small, isolated patches. Never silently rewrite or remove upstream copyright notices.
4. Do not introduce cryptographic primitives, wire formats, key derivation, retry logic or downgrade behavior without a design note, test vectors and review.
5. Do not commit API credentials, signing keys, keystores, Firebase configuration, user data, database files or test secrets.

## Change process

- Use focused branches and small commits.
- Add or update tests for behavioral changes.
- Update architecture/protocol documentation when a trust boundary or persisted state changes.
- Record completed work by appending a dated entry to PROGRESS.md; do not rewrite historical entries.
- Tick checklist items only when there is evidence that the task is complete.
- Do not claim production security, forward secrecy or post-quantum protection without tests and an independent review.

## Upstream code

The official Telegram Android project is included as a pinned submodule at upstream/telegram-android. Do not vendor a second copy. Changes to upstream files must be preserved as attributable patches or as commits in a maintained PQTC fork, with license obligations reviewed before distribution.
