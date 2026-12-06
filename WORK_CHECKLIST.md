# PQTC Engineering Checklist

Legend: [x] verified/completed; [ ] not yet completed. A documentation decision is not the same as a tested implementation.

## Repository and upstream setup

- [x] Verify the authenticated GitHub owner and edwinsamkreju/PQTC.
- [x] Verify the repository default branch (main) and existing visibility.
- [x] Identify the official Telegram Android repository.
- [x] Inspect Telegram Android README, GPL license, Gradle settings and Android build notes.
- [x] Confirm TDLib is already a nested Telegram Android submodule; avoid a duplicate TDLib checkout.
- [x] Pin the Telegram Android upstream source as a Git submodule at a specific commit.
- [ ] Clone PQTC with recursive submodules on a developer machine.
- [ ] Verify all nested submodules initialize and record their revisions.
- [ ] Complete a clean baseline Android build from the pinned upstream checkout.
- [ ] Record baseline build output, APK fingerprint and reproducibility notes.

## Product identity and legal compliance

- [ ] Select PQTC app display name, application ID/package name, icon and signing identity.
- [ ] Obtain a separate Telegram API ID/hash for this application.
- [ ] Configure Firebase or other optional services using PQTC-owned credentials.
- [ ] Review every upstream submodule and bundled dependency license.
- [ ] Establish the distribution license and source-publication process for the derivative application.
- [ ] Confirm branding clearly states that PQTC is unofficial and is not affiliated with Telegram.
- [ ] Configure repository visibility and access controls appropriate for the project.

## Architecture and protocol

- [x] Adopt the existing Telegram Android UI as the base; do not build a replacement Compose chat UI.
- [x] Define the initial integration boundary: application-layer message and attachment gateway around TDLib calls.
- [x] Record no-plaintext-fallback policy for secure conversations.
- [ ] Freeze the adversary model and explicit security properties.
- [ ] Select a maintained, independently reviewed PQ secure-messaging protocol/engine.
- [ ] Complete API, license, platform and standards-profile compatibility review for the selected engine.
- [ ] Specify account identity, device identity, trust verification and key transparency assumptions.
- [ ] Specify message envelope, attachment envelope, replay/reordering handling and downgrade behavior.
- [ ] Specify per-device session model and safe recovery/backup semantics.
- [ ] Produce protocol test vectors and negative test cases.
- [ ] Obtain independent protocol review before implementing production claims.

## Android implementation

- [ ] Build and run the unmodified upstream baseline.
- [ ] Create a minimal PQTC app identity fork/patch set without changing the upstream UI design.
- [ ] Implement a transport-independent PQTC message gateway.
- [ ] Implement encrypted text-message send/receive integration.
- [ ] Implement chunked attachment encryption/decryption.
- [ ] Implement local encrypted protocol-state storage and key protection.
- [ ] Implement contact identity verification and safety-code UX using existing Telegram UI patterns.
- [ ] Implement clear secure-session state and user-visible failure states.
- [ ] Add strict prevention of accidental plaintext sends in secure chats.
- [ ] Add instrumentation without logging secrets or plaintext.

## Quality, security and release

- [ ] Unit-test serialization, encryption boundaries and key lifecycle.
- [ ] Test malformed, truncated, oversized and replayed records.
- [ ] Test two-device handshake and bidirectional message exchange.
- [ ] Test attachment integrity and interrupted uploads/downloads.
- [ ] Test process death, offline delivery, reordering and duplicate updates.
- [ ] Test database restore, backup rollback and lost-device revocation.
- [ ] Run static analysis, dependency/license scans and Android lint.
- [ ] Perform independent cryptographic and application security audit.
- [ ] Publish complete corresponding source and notices as required by upstream licenses.
- [ ] Produce signed, reproducible release builds with PQTC-owned keys.
- [ ] Publish a transparent security limitations statement.
