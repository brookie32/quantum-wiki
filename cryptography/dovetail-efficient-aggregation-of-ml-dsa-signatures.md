---
title: "Dovetail: Efficient Aggregation of ML-DSA Signatures"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3543"
summary: "Post-quantum signatures are large: under ML-DSA, NIST's primary post-quantum signature standard, a signature takes at least 2,420 bytes, compared with 64 bytes for the elliptic-curve signatures it rep"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Post-quantum signatures are large: under ML-DSA, NIST's primary post-quantum signature standard, a signature takes at least 2,420 bytes, compared with 64 bytes for the elliptic-curve signatures it replaces. Systems that check many signatures therefore need to compress them into one short proof that every signature in a batch is valid. For ML-DSA, this proof must cover both hashing (SHAKE256), which is cheap to prove over binary fields, and modular arithmetic, which is cheap to prove over prime fields. We present Dovetail, a lattice-based SNARK for aggregating ML-DSA signatures at all three security levels of the standard. On an Apple M5 Max laptop, our implementation aggregates about 27,000 ML-DSA-44 signatures per second. It compresses a batch of 32,768 signatures into a proof of about 114 KB, about 700 times smaller than the signatures themselves and 14 times smaller than the aggregate from recent work on ML-DSA aggregation by Zhang and Zhang (ePrint 2026). The proof grows by only about 1 KB each time the batch size doubles. For large enough batch sizes, checking the proof takes less work than verifying the signatures directly, and producing it takes only 22–33 times as much. Dovetail proves the SHAKE256 hashing in ML-DSA verification over a binary field and the modular arithmetic over prime fields, yet commits to every witness value only once, as bits, with a single lattice commitment scheme. A single joint opening then suffices for both the hashing and the arithmetic, which keeps the proof small. We prove Dovetail knowledge sound in the classical random-oracle model under Module-SIS.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3543) | 2026-12-22
