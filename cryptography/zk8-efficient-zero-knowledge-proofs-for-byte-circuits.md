---
title: "zk8: Efficient zero-knowledge proofs for byte circuits"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3620"
summary: "Succinct proofs (such as zkSNARKs) are powerful: in principle, an untrusted prover can persuade a verifier that the prover faithfully executed any agreed computation. In practice, however, the set of "
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Succinct proofs (such as zkSNARKs) are powerful: in principle, an untrusted prover can persuade a verifier that the prover faithfully executed any agreed computation. In practice, however, the set of computations amenable to proving is highly limited. Thus, an increasingly common compromise is to restrict focus to one class of computations and design a suitable protocol for the class. We take that path and focus on byte circuits, a new abstraction that generalizes Boolean circuits, in which the gates are arbitrary functions of bytes; this abstraction naturally reflects bitwise operations, 8-bit floating point (FP8), machine integer arithmetic, AES, regular expression matching, and more. We describe the design, implementation, and experimental evaluation of zk8, a zero-knowledge proof protocol for byte circuits. zk8 builds on prior sum-check-based protocols and introduces several new techniques. Experiments indicate that zk8 achieves orders of magnitude higher throughput when compared with natural baselines.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3620) | 2026-12-24
