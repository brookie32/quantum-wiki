---
title: "Full-Density SIMD for Homomorphic Secret Sharing"
date: "2026-12-19"
updated: "2026-12-22"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3478"
summary: "In lattice-based homomorphic secret sharing, packing by the Chinese remainder theorem (CRT) fills all N slots of a degree-N ring, but coefficients can grow with multiplicative degree. Interval and ten"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

In lattice-based homomorphic secret sharing, packing by the Chinese remainder theorem (CRT) fills all N slots of a degree-N ring, but coefficients can grow with multiplicative degree. Interval and tensor encodings keep coefficients small at lower density. For power-of-two N, we give a two-server public-key scheme with all N slots and a fixed coefficient bound. To multiply a stored vector by an encrypted input, the servers change basis, perform one base multiplication and locally restore the coefficients and their tag. The leveled scheme hides inputs from either server under decisional Ring-LWE. With k Fourier passes per direction, 2le klelog_2 N, one multiplication uses O(kN^{1/k}) public products and O(kN^{1/(2k)}) switches, each a distributed decryption that updates a tag. The switch count is optimal up to constants at depth 2k in a linear model. At k=log_2 N the cost is O(log N) ring operations. A second factorization retains logarithmic work and removes a factor of log N from our bound on modulus bit length. At 32{,}768 slots our leveled two-pass implementation takes 26.69,mus per slot per server for Boolean multiplication. With full batches on the same core, it achieves 3.02imes and 3.04imes the throughput of our implementations of interval encoding and Kim's second tensor construction (C2), respectively. A load and a product require 1.03 GB of public material.



## Related
- [[rank-measures-and-exponential-lower-bounds-for-multilinear-s|Rank Measures and Exponential Lower Bounds for Multilinear Secret Sharing]]
- [[sub-cubic-homomorphic-matrix-multiplicationsub-cubic-homomor|Sub-Cubic Homomorphic Matrix Multiplication]{Sub-Cubic Homomorphic Matrix Multiplication via Self-Dual Normal Bases]]
- [[two-limb-crt-ring-lwe-encryption-with-exact-decryption-and-p|Two-Limb CRT Ring-LWE Encryption with Exact Decryption and Public Re-randomization]]

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3478) | 2026-12-19
