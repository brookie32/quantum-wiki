---
title: "Generic Signatures with Post-Compromise Accountability"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3686"
summary: "When an online signing key leaks, a valid signature alone no longer tells a verifier whether the legitimate signer approved the message. Signatures with post-compromise accountability ((mathsf{SPCA}^{"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

When an online signing key leaks, a valid signature alone no longer tells a verifier whether the legitimate signer approved the message. Signatures with post-compromise accountability ((mathsf{SPCA}^{+})) allow anyone to check this once the signer discloses an accountability verification key. An interesting property of (mathsf{SPCA}^{+}) is that, before disclosure, even someone who knows the online signing key cannot efficiently distinguish accountable signatures from ordinary ones. However, a recent construction uses an inner signature as the randomness for an outer signature. To achieve indistinguishability, it requires pseudorandom inner signatures. This rules out using post-quantum schemes such as ML-DSA directly for inner signing. Can we construct (mathsf{SPCA}^{+}) schemes from ordinary signatures while preserving indistinguishability before disclosure? What is the minimal computational assumption needed for their existence? We give a generic construction with two instantiations, one that masks the inner signature and one that encrypts it. Both require only existential unforgeability under chosen-message attacks (EUF-CMA) from the underlying signature schemes. In the standard model, secure (mathsf{SPCA}^{+}) schemes exist if and only if one-way functions exist. Our encryption-based construction keeps the outer public key unchanged. We prove its security in the classical and quantum random-oracle models assuming key-committing encryption with pseudorandom ciphertexts. Neither construction requires pseudorandom signatures. With ML-DSA-65 in both roles, the two underlying signatures total 6,618 bytes. Masking adds 32 bytes to this total and encryption adds 64.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3686) | 2026-12-30
