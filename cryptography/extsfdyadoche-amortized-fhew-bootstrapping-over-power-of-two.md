---
title: "extsf{DyadocHE}: Amortized FHEW Bootstrapping over Power-of-Two Cyclotomics"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3321"
summary: "Amortized FHEW/TFHE bootstrapping improves throughput by refreshing multiple ciphertexts simultaneously within polynomial moduli. Existing constructions face a sharp trade-off: transform-based schemes"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Amortized FHEW/TFHE bootstrapping improves throughput by refreshing multiple ciphertexts simultaneously within polynomial moduli. Existing constructions face a sharp trade-off: transform-based schemes for general secrets (Guimarães et al., ASIACRYPT 2023; Paiva et al., TCHES 2025; Wu et al., ASIACRYPT 2026) rely on prime-order cyclotomics, whereas power-of-two constructions (Guimarães and Pereira, CCS 2025; Li et al., USENIX Security 2026) achieve practical efficiency only with sparse secrets. We present extsf{DyadocHE}, the first efficient amortized FHEW bootstrapping framework for general secrets natively over power-of-two cyclotomics. Overcoming the prime-modulus requirement of NTT-based transforms, we design Transposed Cyclotomic CRT, an exact sparse factorization of negacyclic polynomial multiplication over mathbb Z_{2^kappa} tailored specifically to amortized blind rotation. Across rho stages for batch size n, this factorization achieves O(2^{rho-1}n^{1/rho}) amortized complexity with lightweight reconstruction layers. Consequently, the preceding computation can be reused across arbitrary lookup tables (LUTs), enabling efficient multi-LUT evaluation on each message without noise amplification or precision loss. To exploit the security surplus of high-precision 64-bit RLWE rings, we further instantiate ours under NTRU. Beyond NTRU's usual compact representation, carefully designing the initial blind rotation eliminates inter-stage GSW scheme switching, reduces rho-stage noise from widetilde O(n^rho) to widetilde O(n^{(rho+1)/2}), and delivers faster execution with smaller keys. We implement extsf{DyadocHE} under both RLWE and NTRU, achieving amortized runtimes of 16.63–143.12,ms under RLWE and 6.37–41.35,ms under NTRU across precisions of 6 to 8 bits.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3321) | 2026-12-11
