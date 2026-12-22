---
title: "Security Margins at Negligible Cost in FHE Bootstrapping with Sparse Secrets"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3528"
summary: "Sparse secret keys are widely used in Fully Homomorphic Encryption (FHE) for efficiency. Sparse-secret encapsulation combines the benefits of dense secrets for secure encryption with large moduli and "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Sparse secret keys are widely used in Fully Homomorphic Encryption (FHE) for efficiency. Sparse-secret encapsulation combines the benefits of dense secrets for secure encryption with large moduli and sparse secrets for efficient bootstrapping. However, Hou, Jiang, and Ogilvie (CRYPTO 2026) recently improved attacks on Ring Learning with Errors (RLWE) encryption with sparse secrets by exploiting the ring structure. Some parameter sets proposed in prior work have been reported to fall short of their claimed security levels given the updated attack estimates. Further attacks may lower the security of sparse secrets even more. This requires sparse secrets to be less sparse to maintain the same security level, which in turn makes bootstrapping less efficient. We propose a method that can increase the security margins of sparse secrets. Building on existing key-switching techniques, we use a smaller modulus during sparse-secret encapsulation in bootstrapping, requiring only minimal changes to the bootstrapping algorithm. CKKS typically uses RNS-based decomposition during key switching, which is not compatible with a smaller modulus, so we instead use a radix decomposition. We implement our method, run extensive benchmarks and noise measurements, study the theoretical noise behavior, and estimate the security of our parameter sets using state-of-the-art estimators. For example, the estimated security against sparse-secret attacks rises from 464.5 to 559.2 bits and from 161.8 to 183.7 bits for Hamming weights 128 and 32, respectively. In our benchmarks, bootstrapping runtime remains effectively unchanged. These results demonstrate that substantially larger security margins can be obtained without performance penalties, migration, or substantial engineering changes.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3528) | 2026-12-22
