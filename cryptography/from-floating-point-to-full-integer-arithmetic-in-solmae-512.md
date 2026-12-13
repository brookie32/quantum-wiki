---
title: "From Floating-Point to Full-Integer Arithmetic in SOLMAE-512: Implementation and Experimental Evaluation"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3323"
summary: "SOLMAE is an NTRU lattice-based post-quantum digital signature scheme that relies on floating-point arithmetic for FFT operations and Gaussian sampling. This paper investigates three Python implementa"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

SOLMAE is an NTRU lattice-based post-quantum digital signature scheme that relies on floating-point arithmetic for FFT operations and Gaussian sampling. This paper investigates three Python implementations of SOLMAE-512: the original floating-point (FP) implementation, a strict Type-2 fixed-point implementation (v4), and its optimized full-integer successor (v5). Both v4 and v5 eliminate floating-point operations from the numerical signing path. All 74,096 differential arithmetic comparisons between v4 and v5 passed, and all three implementations generated valid signatures in 1,000 trials without numerical exceptions. The mean signing times were 28.43, 424.47, and 326.75~ms for FP, v4, and v5, respectively. Compared with v4, v5 reduced signing time by 23.02%, while remaining 11.49 times slower than FP. These results demonstrate the functional feasibility of integer-only signing and the effectiveness of arithmetic optimization. However, Gaussian sampling distributional equivalence and side-channel resistance remain open issues. The source code and experimental results are publicly available under the MIT License for reproducibility.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3323) | 2026-12-12
