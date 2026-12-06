# PQTC Protocol Workspace

This directory will contain the formal protocol specification, versioned message/attachment envelope formats, deterministic test vectors, parser constraints and security review notes.

No production wire format or cryptographic implementation is committed yet.

## Required artifacts before implementation

- security goals and adversary model;
- selected reviewed PQ secure-messaging protocol and exact implementation/version;
- identity and device-authentication model;
- handshake and key-rotation semantics;
- message and attachment framing with strict size limits;
- replay, duplicate, reordering and skipped-message handling;
- version negotiation and fail-closed downgrade rules;
- persistence, device enrollment, revocation and recovery model;
- positive and negative test vectors;
- independent review notes and decisions.

Do not place real private keys, recovery phrases, test user data or secrets in this directory.
