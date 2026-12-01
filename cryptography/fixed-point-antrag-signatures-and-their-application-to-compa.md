---
title: "Fixed-Point Antrag Signatures and Their Application to Compact Identity-Based Signatures"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3112"
summary: "We give concrete security bounds and a complete fixed-point implementation of Antrag [ENS+23], a compact NTRU signature scheme with annular trapdoors. The implementation covers key generation, key pre"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

We give concrete security bounds and a complete fixed-point implementation of Antrag [ENS+23], a compact NTRU signature scheme with annular trapdoors. The implementation covers key generation, key preparation, and randomized ordinary and message-recovery signing at degrees 512, 768, and 1024. We prove unforgeability in the classical random-oracle model under a multi-target short-preimage assumption for the accepted-key distribution. Certified transfers to the finite implementations account for preparation errors, finite sampling, observable retries, and failures at 2^{64} signing queries. We provide two signers sharing the key structure, parameters, and signature formats. The Cholesky signer adapts the exact-center construction of concurrent work by Zhang et al. [ZKLY26], extending it to degree 768 with certified interval preparation; the Crown signer realizes Prest's Hybrid-Sampler with continuous perturbations. For the benchmark configurations on Apple M5 and Intel Core i7-13700, Cholesky achieves 1.68--2.06 times the ordinary prepared-signing throughput of the measured Q_{64.64} Falcon baseline at degrees 512 and 1024, although core preparation and key generation take longer. On these processors, Crown prepares a key 3.0--4.5 times as fast as Cholesky. On Cortex-M4 with shared SHAKE256 and lazy acceptance, Cholesky uses 5.5% fewer signing cycles than FN-DSA fx32.64 at degree 512 and 9.1% fewer at degree 1024, with 4--5% less signing SRAM. Across the three degrees, Crown requires about one tenth of Cholesky's key-preparation cycles. At degrees 512 and 1024 its prepared key uses 60--63% less flash than FN-DSA's. Finally, message recovery in the private-key generator's certificate yields a certificate-based identity-based signature scheme with complete signatures of 1,951, 2,973, and 3,900 bytes at the three degrees, respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3112) | 2026-11-29
