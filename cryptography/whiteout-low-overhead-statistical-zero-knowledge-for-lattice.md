---
title: "Whiteout: Low-Overhead Statistical Zero Knowledge for Lattice-Based Succinct Arguments"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3534"
summary: "Lattice-based polynomial commitments have made post-quantum succinct arguments small and fast to verify: the Jolt zkVM compiled with the Akita polynomial commitment (ePrint 2026) proves RISC-V executi"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Lattice-based polynomial commitments have made post-quantum succinct arguments small and fast to verify: the Jolt zkVM compiled with the Akita polynomial commitment (ePrint 2026) proves RISC-V executions of up to 2^{30} cycles with proofs of about 100 KB that verify in tens of milliseconds. But these arguments are not zero knowledge, and existing lattice-based zero-knowledge arguments have large proofs, slow verification, or hide the witness only computationally under Module-LWE. We present Whiteout, a compiler that makes any sumcheck-based argument over Akita statistically zero knowledge and keeps it sound under Module-SIS. Whiteout ports the BlindFold recipe for elliptic-curve arguments (Vega, S&P 2026) to lattices: hide the prover's messages, defer the verifier's checks on them, randomize the witness of those checks, and prove the randomized statement without zero knowledge. As in the LaZer toolkit (ePrint 2026), the prover randomizes only the short witness left after a few Akita folds, using an LNP22-style Sigma-protocol (CRYPTO 2022). The overhead thus stays nearly fixed as the statement grows. For efficiency, structured projections check the exact norm of the masked witness with no digits or range checks, and Gärtner's iterative rejection sampling (CRYPTO 2025) narrows the mask. We implement Whiteout and measure its overhead on Jolt and Aerie (ePrint 2026), which aggregates Falcon signatures. For Jolt traces of 2^{20} to 2^{24} cycles, enough to prove possession of a valid mobile driving licence, it adds 7 to 13 KiB to the proof and, on one thread, 2.2 to 25% to proving time and 7 to 10 ms to verification. For 32,768 Falcon-512 signatures in Aerie, it adds 12.4 KiB (0.9%) to the aggregate and 0.17 s to aggregation with 16 threads. Against the LaZer toolkit, the closest prior system, Whiteout's zero knowledge is over 40 times cheaper for the verifier and also adds less to proof size and proving time.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3534) | 2026-12-22
