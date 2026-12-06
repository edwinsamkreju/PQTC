# PQTC Architecture — Android First

## 1. Product decision

PQTC is an unofficial Android client derived from the official Telegram Android application. It will reuse the existing Telegram Android UI. It will not build a parallel Jetpack Compose chat interface.

Telegram's existing account, navigation, chat list, conversation screen, media picker and delivery experience remain the presentation and account layer. PQTC adds security controls and cryptographic services behind those existing screens.

## 2. Target boundary

The design target is application-layer end-to-end encryption between compatible PQTC installations. Telegram's MTProto transport remains responsible for account access, delivery and routing; MTProto is not modified.

Outgoing secure content must be encrypted locally before it is handed to Telegram/TDLib. Incoming secure content must be recognized, authenticated and decrypted locally before the existing UI is allowed to render it.

Both participants must use a compatible PQTC build. Ordinary Telegram clients cannot read PQTC ciphertext. Server-side search, preview generation and other server-side content features cannot be assumed to work for encrypted content.

## 3. Logical components

    Existing Telegram Android UI (kept)
                 |
                 v
    PQTC UI adapters / secure-chat state
                 |
                 v
    PQTC message gateway <----> PQTC attachment gateway
                 |
                 v
    Protocol engine boundary (reviewed implementation; not selected yet)
                 |
           +-----+----------------------+
           |                            |
           v                            v
    Encrypted local state          Key/identity services
    (SQLCipher or equivalent)      Android Keystore / hardware-backed keys
           |
           v
    Existing Telegram Android / TDLib transport
           |
           v
    Telegram delivery infrastructure (ciphertext for secure PQTC payloads)

The diagram is conceptual. Actual insertion points must be proven against the pinned Telegram source and covered by integration tests.

## 4. Telegram/TDLib integration

- Keep the upstream UI and application lifecycle.
- Locate and isolate the existing outbound text/media calls and inbound update handling.
- Introduce a PQTC gateway so the UI does not directly call cryptographic primitives.
- Secure-chat outgoing text is serialized, authenticated and encrypted before transport.
- Secure-chat incoming records are authenticated and decrypted before display.
- Attachments are encrypted client-side in bounded chunks; Telegram transports only encrypted attachment bytes.
- Do not replace or casually modify TDLib's own database encryption. TDLib supports a user-provided local database encryption key; PQTC protocol state is a separate storage domain.
- Do not assume a transport send callback proves peer delivery or successful decryption.
- Keep normal Telegram chats behaviorally distinct from PQTC secure chats, with explicit user-visible mode indicators.

## 5. Protocol-engine boundary

No custom cryptographic ratchet will be designed from scratch in application code. The implementation must select a maintained, reviewed post-quantum secure-messaging engine and document its exact protocol/profile/version, algorithms and standardization status, Android/JNI/Rust integration, license, identity authentication, replay/reordering rules, forward-secrecy properties, multi-device semantics, recovery limitations and downgrade behavior.

The selection is an explicit project gate, not a presumed dependency.

## 6. Identity and key lifecycle

Separate account root identity, device identity, handshake state, message-ratchet state, attachment keys and local storage keys. Avoid reusing a single seed directly for multiple roles. Use a specified KDF hierarchy with domain separation only after the protocol engine and recovery requirements are selected.

Identity verification must bind the intended person/account to active device keys. A signature by an unknown key does not, by itself, prove the key belongs to the intended contact.

## 7. Multi-device and backup

Do not place a single live mutable ratchet state in a multi-writer cloud vault. Sessions should have explicit per-device endpoints. Any optional recovery snapshot must be encrypted client-side, versioned, authenticated, rollback-aware and clearly documented as a trade-off against forward secrecy. A new device cannot necessarily prove that an untrusted cloud provider supplied the newest snapshot without an independent freshness anchor.

## 8. Fail-closed UX

- A secure conversation never silently falls back to plaintext.
- A peer without PQTC support is clearly identified as unsupported for PQTC E2EE.
- Authentication, key mismatch, stale backup, unsupported version and decryption failures are visible states.
- The app must not show unverified or unauthenticated content as a successfully decrypted secure message.
- Secure-chat search and link previews are local-only unless a future design proves that exposing the necessary data is acceptable.

## 9. Non-goals for the first Android milestone

- Reimplement Telegram UI.
- Modify MTProto protocol framing.
- Claim Telegram server metadata is hidden.
- Claim all Telegram chats are end-to-end encrypted.
- Implement a custom Double Ratchet or PQ ratchet without a reviewed protocol.
- Synchronize live ratchet state between concurrently active devices.
- Claim FIPS compliance or post-quantum security before the selected implementation's profile and test evidence support it.
