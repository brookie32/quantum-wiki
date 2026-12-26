---
title: "LPMGen: Generating Vectorized NTT-Based Polynomial Multipliers for Lattice Cryptography"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3612"
summary: "Building efficient vectorized implementations of NTT-based polynomial multiplication in lattice-based cryptography still demands extensive manual optimization whenever the polynomial ring or target ve"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Building efficient vectorized implementations of NTT-based polynomial multiplication in lattice-based cryptography still demands extensive manual optimization whenever the polynomial ring or target vector architecture changes. We present LPMGen, an automatic code generator targeting AVX2 and AVX-512 with both C and Jasmin backends. It jointly optimizes coefficient layouts and modular reductions across the forward NTT, multiplication in the NTT domain, and inverse NTT, pairing a cost model that shortlists schedules with an autotuner that selects compiled kernels on the target processor. We evaluate complete AVX2 products across 23 distinct dimension--modulus pairs on an Intel Xeon Platinum~8380 processor. In this setting, the generated C code reduces cycle counts compared with exttt{pq-crystals} assembly by 6.9% for ML-KEM and 5.6% for ML-DSA; on AVX2, the Jasmin backend uses 9.5% fewer cycles than exttt{libjade} for ML-KEM and 20.4% fewer than exttt{formosa-mldsa} for ML-DSA. Under Anthropic's FastPQ interfaces, the generated forward transforms lower cycle counts by 10.1%--19.1% on AVX2. Against three NGCC submissions with matched product interfaces and AVX2 forward and inverse NTTs, LPMGen uses 17.1%--42.0% fewer cycles. For the KpqC parameter set HAETAE-2, it uses 1.5% fewer cycles per product than a baseline built from SUPERCOP's AVX2 kernels. For Saber on AVX2 with Clang, LPMGen uses 27.7% fewer cycles than Toom--Cook and 7.1% fewer than the multi-modulus NTT, whereas with GCC it stays within 1% of Toom--Cook and requires 8.2% more cycles than the multi-modulus NTT.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3612) | 2026-12-24
