---
title: "BN254 Below 68 Bits"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3598"
summary: "The pairing-friendly elliptic curve BN254 secures much of Ethereum's zero-knowledge and pairing infrastructure, including rollup state-root bridges, Groth16 privacy pools, KZG data-availability layers"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

The pairing-friendly elliptic curve BN254 secures much of Ethereum's zero-knowledge and pairing infrastructure, including rollup state-root bridges, Groth16 privacy pools, KZG data-availability layers, and aggregate signatures. Originally designed for 128-bit security, BN254 has seen its classical safety margin steadily eroded by the Tower Number Field Sieve, most recently to roughly 78 bits in the academic literature and 74 bits on public benchmarks. Unlike generic discrete-logarithm searches that attack one key at a time, number-field-sieve attacks split into a heavy one-time precomputation performed once for the entire curve, followed by inexpensive per-target queries against the resulting lookup table. By unlocking a twelve-fold algebraic symmetry of BN254 that shrinks the linear-algebra matrix twelvefold--cutting quadratic solver work by a factor of 144--and performing sparse linear algebra without big-integer multiplications, we lower BN254's one-time precomputation cost to 67.8 bits of elliptic-curve work (66.2 bits under benchmark calibration). Hardware synthesis in a 7nm process indicates that building this shared table remains a state-scale effort (roughly 200M-360M on custom 3nm ASICs, or multi-billion dollars on commercial GPUs), so full-entropy Ethereum mainnet contracts remain secure today. Once built, however, the finished table fits on a single 30 TB SSD and enables rented GPUs to forge proofs across seven BN254 protocol classes within hours to days. Finally, we rule out twenty-two candidate shortcuts toward 60 bits, explain why number-field sieving dominates recent cube-root attacks on BN254, and validate our pipeline through live GPU curve breaks and real Ethereum pairing-contract tests.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3598) | 2026-12-23
