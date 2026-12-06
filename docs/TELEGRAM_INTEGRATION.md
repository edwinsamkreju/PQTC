# Telegram Android Integration Strategy

## Decision: reuse the existing Android app and UI

PQTC will start from the official Telegram Android codebase and keep its existing UI. There will be no separate Compose-based replacement for chat screens. PQTC-specific changes should be integrated as small adapters/services and existing UI components should be extended only where secure-chat actions or status are needed.

## Source strategy

The full Telegram Android repository is a pinned submodule at upstream/telegram-android. PQTC's own documents and future integration patches live outside the submodule. This keeps provenance and upstream updates explicit.

For code changes, use a maintained PQTC fork or a reviewed patch series against the pinned upstream. Do not edit files in the submodule and assume those edits are tracked by the parent PQTC repository; they are not. A submodule records only a commit pointer.

## Integration points to map (not yet implemented)

- Outbound text send: identify the central send path and every path that can create a user-visible message.
- Inbound updates: find where TDLib updates become app messages and where message content is rendered.
- Media: locate attachment selection, pre-upload processing, upload, download and save/share flows.
- Notifications: prevent plaintext in lock-screen previews, notification history and wearable notifications when secure-chat privacy settings require it.
- Search/previews: avoid sending plaintext to server-side indexing or preview services.
- Edits/deletes/reactions/replies/forwarding: define protocol behavior for each before allowing it in secure chats.
- Multi-account and multi-device: ensure protocol state is keyed by the correct account, contact and device endpoint.

## Message path

Outbound secure message:
1. Existing chat UI receives the user's action.
2. UI calls the PQTC message gateway for a secure session.
3. Gateway asks the selected protocol engine to create an authenticated encrypted record.
4. Gateway converts the record to a supported Telegram transport payload.
5. TDLib sends it.
6. UI reflects sending/delivery state without treating server acceptance as proof of peer decryption.

Inbound secure message:
1. TDLib update reaches the app.
2. PQTC gateway identifies the protocol envelope and expected session.
3. Gateway validates bounds and authenticates/decrypts through the engine.
4. Only verified plaintext is passed to existing display components.
5. Invalid or unsupported envelopes remain clearly failed/untrusted; never display them as successfully decrypted messages.

## Media path

Encrypt file chunks locally before upload. Authenticate chunk ordering, attachment identity, size and final completion. Decrypt and verify locally after download. Avoid plaintext temporary files and clean up partial artifacts after failure.

## Compatibility and downgrade

- Both participants must run compatible PQTC clients.
- Regular Telegram chats remain separate from PQTC secure chats.
- Secure mode is explicit and visually unambiguous.
- A secure send never silently falls back to ordinary plaintext.
- The exact Telegram message/attachment envelope and size limits must be validated against the pinned source and tested before protocol freeze.

## App identity and upstream requirements

Use a unique application ID, PQTC-owned API credentials, PQTC signing material and distinct branding. The Telegram upstream README explicitly asks third-party app developers to make their unofficial status clear and not use Telegram's standard logo.
