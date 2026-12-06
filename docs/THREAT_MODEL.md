# PQTC Threat Model — Initial Draft

This is a design baseline, not a completed formal security review.

## Assets

- plaintext messages and attachments;
- account and device identity keys;
- handshake secrets and message-ratchet state;
- local encrypted databases and attachment caches;
- backup/recovery material;
- contact verification records;
- user-visible secure-session state.

## Adversaries and risks

- passive network observer and harvest-now/decrypt-later adversary;
- compromised or malicious Telegram transport infrastructure;
- message injection, modification, replay, duplication, reordering and truncation;
- contact/key substitution and malicious or stale pre-key bundles;
- stolen, unlocked, rooted or malware-compromised device;
- cloud backup compromise, replacement, deletion or rollback;
- malicious second device or concurrent device updates;
- malicious app update, build pipeline or dependency;
- accidental plaintext fallback or leakage through notifications, logs, previews, backups or crash reports.

## Security goals to specify and test

- confidentiality and authenticity of secure-message contents and attachments between authenticated PQTC endpoints;
- explicit contact and device identity verification;
- resistance to replay and message-order manipulation;
- documented forward-secrecy and post-compromise-security properties from a reviewed protocol;
- fail-closed behavior when secure messaging cannot be established;
- protection of local secret material at rest, subject to device compromise limits;
- controlled device enrollment and revocation;
- clear user-visible distinction between secure and ordinary Telegram conversations.

## Known limitations

- Telegram continues to receive account, IP, timing, routing and social-graph metadata.
- The peer must run compatible PQTC software to decrypt PQTC content.
- An unlocked or fully compromised endpoint can expose plaintext and keys.
- A cloud provider can delete or withhold encrypted backup objects; encryption does not guarantee freshness or availability.
- A new device cannot necessarily detect rollback without a trusted freshness anchor outside the same untrusted cloud account.
- Secure payloads may lose Telegram server-side search, previews and other content-aware features.
- Notification text, Android recents/screenshots, accessibility services and clipboard behavior require separate leakage analysis.

## Required design decisions

- Select and pin a reviewed PQ secure-messaging protocol/engine.
- Define precisely what post-quantum means for initial key establishment and ongoing ratchet steps.
- Define identity trust bootstrapping, fingerprint comparison and device certificates.
- Define multi-device semantics without multi-writer shared live ratchets.
- Define recovery and backup trade-offs against forward secrecy.
- Define metadata exposure, message size limits and denial-of-service bounds.
- Define update authenticity, rollback protection and secure key migration.

## Release rule

Do not market or label PQTC as quantum-secure, zero-knowledge or production E2EE until the implementation has passed protocol conformance, adversarial testing and an independent cryptographic/application security audit.
