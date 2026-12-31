---
title: "The Privacy We Lost: On Deniability in FIDO2/WebAuthn"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3701"
summary: "Public-key authentication can leave evidence that password authentication does not: a relying party can retain signatures, and an adversary holding its credential database can test a subsequently seiz"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Public-key authentication can leave evidence that password authentication does not: a relying party can retain signatures, and an adversary holding its credential database can test a subsequently seized authenticator for service membership. We study these two threats in FIDO2/WebAuthn without changing the authenticator. A modified client replaces each ECDSA signature with an OR-proof of knowledge of either the signature or a dedicated relying-party secret key. The relying party can therefore generate indistinguishable proofs itself. We give a common model for authentication and registration deniability, make client state explicit, and characterize the limits of protection after token seizure. A token and a server alone cannot prevent membership testing when their combined state still suffices for authentication and the seized token remains usable. Our stronger construction separates an encrypted credential identifier from its decryption key, retained by the client, and uses None attestation. Its protection is conditional on client-state secrecy and a token interface that does not enumerate or otherwise reveal hidden credentials. Our operation count for authentication gives six elliptic-curve scalar multiplications at the client and six at the server if the first candidate for the signature verification point yields an accepting proof. The resulting design preserves the hardware interface while adding explicit software trust and recovery requirements.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3701) | 2026-12-30
