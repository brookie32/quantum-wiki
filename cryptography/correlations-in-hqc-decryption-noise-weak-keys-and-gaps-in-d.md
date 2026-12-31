---
title: "Correlations in HQC Decryption Noise: Weak Keys and Gaps in DFR Models"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3689"
summary: "HQC is a code-based key encapsulation mechanism whose IND-CCA2 security requires a negligible decryption failure rate (DFR). Because exact analysis of the decryption noise is intractable, existing DFR"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

HQC is a code-based key encapsulation mechanism whose IND-CCA2 security requires a negligible decryption failure rate (DFR). Because exact analysis of the decryption noise is intractable, existing DFR bounds are proved in simplified models such as Model~2 of the HQC specification, which treats the noise distribution as invariant under coordinate permutations. We show that Model~2 misses strong correlations produced by cyclic polynomial multiplication: across all three HQC parameter sets, we prove that every nonzero-frequency complex Fourier coefficient of the integer noise products has a much heavier tail than under Model~2. Because HQC's inner code blocks occupy contiguous intervals of the ring, large low-frequency components raise the error rate on roughly half of all blocks at once without increasing the expected total weight. Combining this analysis with single-block simulations gives heuristic outer-threshold failure estimates of 2^{-120.4} (HQC-1), 2^{-172.5} (HQC-3), and 2^{-225.5} (HQC-5). All three lie above the specification's Model~2 bounds by factors of 2^{7.5}, 2^{23.9}, and 2^{31.5}. Finally, we describe a class of weak keys whose secret polynomials have large low-frequency Fourier coefficients; these keys have far higher failure rates than Model~2 predicts and account for almost all of this excess.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3689) | 2026-12-30
