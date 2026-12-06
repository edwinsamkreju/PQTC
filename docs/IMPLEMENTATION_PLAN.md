# Implementation Plan

## Phase 0 — Reproducible upstream baseline

Goal: prove the official Android base can be built and run before PQTC changes.
- Clone with recursive submodules.
- Verify Telegram Android and TDLib pins.
- Install the upstream-specified Android Studio, SDK, NDK and Gradle toolchain.
- Build the unmodified app and run it on a test device.
- Record build variant, commit, toolchain, APK hash and blockers.

Exit criteria: clean, reproducible baseline build; no PQTC code yet.

## Phase 1 — PQTC application identity and compliance

- Select product display name, icon and application ID.
- Obtain a separate Telegram API ID/hash.
- Create PQTC-owned Firebase/service configuration if needed.
- Remove references to upstream release/signing credentials from the PQTC build path.
- Audit GPL obligations, nested submodule licenses and source publication process.

Exit criteria: distinct unofficial app identity and compliant development/distribution plan.

## Phase 2 — Integration seam

- Map the pinned source's outbound send path, inbound update path, media upload/download path and UI lifecycle.
- Add a transport-independent message gateway interface.
- Add a no-op adapter and integration tests.
- Preserve existing UI; add only necessary secure-chat indicators, identity-verification screens and failure states using established Telegram UI components.

Exit criteria: existing app works unchanged with a tested, no-op PQTC seam.

## Phase 3 — Protocol and engine selection (security gate)

- Freeze assets, adversaries and security claims.
- Evaluate maintained PQ-capable secure-messaging engines against platform support, algorithms/profile, license, audit history, API stability and test-vector availability.
- Select one exact engine/version and write an architecture decision record.
- Specify handshake, authentication, ratchet, attachments, serialization, replay, recovery, version negotiation and downgrade behavior.
- Obtain external protocol review.

Exit criteria: reviewed protocol spec and test vectors. No bespoke cryptographic construction.

## Phase 4 — Two-device encrypted text proof

- Add engine adapter via the selected supported native interface (JNI/FFI as applicable).
- Add authenticated secure-session establishment and contact verification.
- Encrypt before TDLib send; decrypt only after authentication on receive.
- Prevent secure-message plaintext fallback.
- Test malformed, replayed, reordered, duplicate and unsupported-version inputs.

Exit criteria: two test devices exchange only authenticated ciphertext through Telegram transport; negative tests pass.

## Phase 5 — Attachments and local persistence

- Implement chunked authenticated attachment encryption with per-attachment keys and integrity verification.
- Integrate with existing Telegram media selection, upload and download flows.
- Persist protocol state in a separate encrypted state store; keep TDLib's own storage model intact.
- Define lock-screen notification, preview, cache deletion and logging rules.

Exit criteria: attachment tamper tests and local key/state lifecycle tests pass.

## Phase 6 — Device continuity and recovery

- Design per-device sessions and explicit device enrollment/revocation.
- Add optional encrypted recovery snapshots only after the forward-secrecy trade-off is reviewed.
- Add freshness/rollback policy and test concurrent-device and restore scenarios.

Exit criteria: no shared multi-writer live ratchet state; restore semantics documented and tested.

## Phase 7 — Hardening and release

- Run static analysis, dependency/SBOM and license scans.
- Fuzz parsers and test lifecycle, storage, backup, notification and update paths.
- Conduct independent cryptographic and app security audits.
- Publish corresponding source and notices as required.
- Create signed release builds with PQTC-owned keys.
- Publish explicit limitations and incident-response contact.

Exit criteria: audit findings triaged, critical/high issues resolved, source obligations met, and release security claims match evidence.
