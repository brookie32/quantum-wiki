---
title: "Decoding-Enforced Verification in Code-Based Digital Signatures"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3677"
summary: "Code-based cryptography is a well-established candidate for post-quantum security, with the McEliece cryptosystem offering decades of resistance against both classical and quantum attacks. However, th"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Code-based cryptography is a well-established candidate for post-quantum security, with the McEliece cryptosystem offering decades of resistance against both classical and quantum attacks. However, the design of efficient and secure code-based digital signature schemes remains challenging. Classical constructions such as the Courtois–Finiasz–Sendrier (CFS) scheme rely on decoding random syndromes and suffer from impractical signing complexity, while alternative approaches may base verifi cation on linear consistency relations that do not inherently enforce decoding hardness. In this paper, we present a concrete code-based digital signature scheme and intro duce the principle of decoding-enforced verification, under which signature verification is designed so that acceptance necessarily implies the existence of a low-weight solution to a parity-check equation. Under this principle, verification does not rely solely on the satisfaction of linear equations, but instead ensures that successful verification implies the existence of a solution to an underlying decoding problem. Accordingly, verification reduces to checking a fixed-weight decoding constraint, while signing employs a structured trapdoor to enable efficient low-weight preimage sampling. We show that the proposed scheme achieves existential unforgeability under adaptive chosen-message attacks (EUF-CMA) in the random oracle model, with security reducing to the hardness of fixed-weight syndrome decoding in both single-target and multi-target (DOOM type) settings. The scheme achieves polynomial-time signing and efficient verification, thereby avoiding the exponential behavior of CFS-style constructions.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3677) | 2026-12-30
