---
title: "Fixed-Depth Lucas Primality Testing with Near-MR Soundness"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3590"
summary: "Secure prime generation underlies RSA and appears in cryptographic protocols such as zero-knowledge proofs and verifiable delay functions. It traditionally relies on the Miller--Rabin (MR) test, whose"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Secure prime generation underlies RSA and appears in cryptographic protocols such as zero-knowledge proofs and verifiable delay functions. It traditionally relies on the Miller--Rabin (MR) test, whose evaluation uses the decomposition n-1=2^k m, where m is odd. The valuation k varies across candidates and determines the evaluation depth of the MR test. Duan et al. (PKC 2026) showed that differing valuations between RSA prime candidates can displace partial-leakage patterns and thereby accelerate branch-and-prune key recovery. Rather than targeting one implementationallowbreak-specific leakage channel, we remove this structural amplifier at the level of the primality criterion itself. The key is a single global constraint on the Jacobi symbol, ig(frac{-D}{n}ig)=-1, where D is the Lucas discriminant. This constraint fixes the strong-Lucas 2-adic depth at one while restricting the possible false witnesses. We count false witnesses over the parameter space induced by the fixed D and normalize by its cardinality, rather than by n. We prove that, for every composite n with smallest prime factor p_{min}(n)geq7, the soundness error of the resulting test FDLucas is below 1/4+0.91/(p_{min}(n)-2). The bound therefore approaches MR's 1/4 as the smallest prime factor grows. We further derive FDTrLucas, a faster trace-based variant with the same soundness error for square-free composites. For non-square-free composites, we bound its larger error and control it through hybrid constructions. We also characterize the bounded information revealed by the one-time search for D and explain why it does not directly instantiate the leakage models of the lattice and branch-and-prune attacks considered here. At a target soundness error of 2^{-128}, our OpenSSL-based FDLucas--FDTrLucas and Solovay--Strassen (SS)--FDTrLucas hybrids incur 47.5% and 18.6% overhead, respectively, over MR(C) for 2048-bit candidates. MR(C) is our fixed-schedule MR baseline, where C denotes the constant-time design goal. Across 600{,}000 exttt{dudect} measurements on each of ARM64 and x86_64, we detect no statistically significant timing difference under our test methodology. These results provide a near-MR alternative that eliminates valuation-induced misalignment by construction.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3590) | 2026-12-23
