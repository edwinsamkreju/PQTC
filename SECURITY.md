# Security Policy

## Current status

PQTC is an early development scaffold. It is not a production secure messenger. The cryptographic protocol has not been implemented or independently audited. Do not use this repository or any build from it for confidential communications.

## Reporting a vulnerability

Until a private security contact is configured, do not publish exploit details, private keys, user messages, account identifiers or reproduction data containing real personal information in a public issue. For now, open an issue with a minimal, non-sensitive description asking the maintainer to establish a private disclosure channel.

## Security engineering rules

- Treat the UI, Telegram account, TDLib, PQTC protocol engine, local storage and backup as separate trust boundaries.
- Fail closed: no plaintext fallback when the peer or session cannot use PQTC.
- Authenticate protocol records and bind all security-relevant metadata.
- Use reviewed cryptographic libraries and protocol specifications; do not invent a new ratchet.
- Keep long-term identity, per-device identity, handshake and message-ratchet keys separate.
- Do not synchronize a live mutable ratchet state between devices.
- Test replay, reordering, duplicate delivery, process death, restore, rollback and account/device compromise cases.
- Do not log plaintext messages, keys, recovery phrases, decrypted attachments or sensitive metadata.
- Require independent cryptographic review before production security claims.
