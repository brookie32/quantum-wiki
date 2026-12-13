---
title: "extsf{CoSPAR}: Convolutional Amortized FHEW Bootstrapping from Sparse Secrets"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3317"
summary: "In FHEW/TFHE bootstrapping, blind rotation natively requires O(n) homomorphic operations for an LWE secret of dimension n. When the secret key is sparse with Hamming weight h ll n, one naturally expec"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

In FHEW/TFHE bootstrapping, blind rotation natively requires O(n) homomorphic operations for an LWE secret of dimension n. When the secret key is sparse with Hamming weight h ll n, one naturally expects the cost to drop to O(h) homomorphic operations. However, the amortized sparse-secret bootstrapping of Guimarães and Pereira (CCS 2025) evaluates each secret shift bit by bit, requiring O(hlog (n/h)) external products per message and leaving an O(log n) multiplicative gap from this target. In this work, we present extsf{CoSPAR}, a convolutional amortized bootstrapping framework that closes this gap and achieves O(h) homomorphic operations per message. Our key observation is that across a batch of n packed ciphertexts, decomposing the accumulators turns each secret shift into a linear convolution, allowing the shift to be evaluated via Fourier transforms rather than O(log n) sequential bit layers. Applying this idea to the shift-based route yields extsf{CoSPAR-S}, which factors each shift into a small number of stages over short windows to keep evaluation keys compact and batch transforms fast. Experimentally, extsf{CoSPAR-S} bootstraps 4-, 6-, and 8-bit messages in 0.80--4.41 ms per message, achieving 2.79--2.89imes speedups over Guimarães and Pereira, and 1.48--4.07imes over BatchBoot (Li et al., USENIX Security 2026). We further extend this convolutional approach to the single-message bucket-based bootstrapping of Jain et al. (CRYPTO 2026) to construct an amortized scheme, extsf{CoSPAR-B}. By synthesizing bucket keys across the batch via one cyclic convolution per bucket, extsf{CoSPAR-B} amortizes their O(n) key-assembly overhead to achieve O(h) homomorphic operations per message, reducing per-message runtime by 4.9--36.3imes.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3317) | 2026-12-11
