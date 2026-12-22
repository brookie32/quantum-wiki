---
title: "Certified List Decoding for Compact Lattice KEMs"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3502"
summary: "Minimizing communication bandwidth |mathsf{pk}|+|mathsf{ct}| in post-quantum lattice key-encapsulation mechanisms (KEMs) exposes a fundamental tension between aggressive ciphertext compression and pro"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Minimizing communication bandwidth |mathsf{pk}|+|mathsf{ct}| in post-quantum lattice key-encapsulation mechanisms (KEMs) exposes a fundamental tension between aggressive ciphertext compression and provable correctness. Compact NTRU and Ring-LWE constructions induce strong cross-coordinate and cross-layer noise dependencies, so prior sub-1,000-byte schemes rely on average-case or coefficient-independence heuristics for decryption failure rates (DFR), whereas irregular quantization partitions incur a quadratic variance penalty that degrades both lattice hardness and encapsulation latency. We resolve this tension through three contributions. First, we prove a general per-key correlated-noise DFR certification theorem for two-layer linear lattice list decoders under a joint sub-Gaussian MGF hypothesis, combining spectral cross-layer decoupling, exact-integer Gershgorin predictor bounds, and an unconditional joint T-th-moment monomial expansion without assuming coordinate independence or conditional MGFs. Second, we eliminate mixed-cell variance inflation via uniform-width scalar cells over R_q=Z_q[X]/(X^{512}+1), obtaining three NIST Category~1 KEMs with exact-integer certified per-key DFR 2^{143} MATZOV classical gates: extbf{KEM824} (q=129, zero-rejection, 448+376=824~B), extbf{KEM875} (prime q=193, native NTT, 485+390=875~B, >2^{150} gates), and extbf{KEM797} (q=111, zero-rejection, 434+363=797~B); we also prove via discrete Voronoi enumeration that 4E_8 and 4D_4^* vector quantizers are dominated under exact sub-Gaussian certification. Third, we give self-contained, executable conditional IND-CCA2 reductions in the ROM+PRF and zero-QRAM QROM+qPRF models explicitly under certificate-screened NTRU and binary-secret RLWE, with certified fixed-wire reversible simulator overhead <2^{110} elementary gates at Q=2^{80}.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3502) | 2026-12-21
