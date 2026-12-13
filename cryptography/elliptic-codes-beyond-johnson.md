---
title: "Elliptic Codes Beyond Johnson"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3310"
summary: "We give a deterministic polynomial-time list decoder up to capacity for full one-point elliptic curve codes on any prescribed set of evaluation points. At rate R=k/n over F_q, the algorithm finds ever"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We give a deterministic polynomial-time list decoder up to capacity for full one-point elliptic curve codes on any prescribed set of evaluation points. At rate R=k/n over F_q, the algorithm finds every message agreeing with a received word on at least (R+elta)n coordinates, correcting up to a 1-R-elta fraction of errors in n^{O_elta(1)}ext{poly}(log q) bit operations for any fixed elta>0, provided operatorname{char}F_q>max{3,k}. For cryptographic proximity testing, where a verifier batches two received words u,vinF_q^n through a random linear combination u+zv, we prove that at most n^{O_elta(1)} scalars zinF_q are exceptional. For every non-exceptional z, each candidate f agreeing with u+zv on at least (R+elta)n coordinates decomposes as f=f_0+zf_1 with ext{Agr}(f,u+zv)=ext{Agr}(f_0,u)apext{Agr}(f_1,v), establishing exact-support mutual correlated agreement (MCA) up to capacity. Both guarantees extend to width-t interleavings, degree-ell polynomial batching, odd-degree hyperelliptic curves of sublinear genus, and cyclic-subgroup elliptic divisors as used in ECFFT. Specializing the interpolation to first-order curve derivatives gives explicit bounds at concrete block lengths. At rate 1/4 and length n=2^{18}, we obtain list decoding and MCA up to 52.52% errors (exceeding both the 50% designed-distance and Singleton Johnson bounds), with soundness error below 2^{-149} over 252-bit fields.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3310) | 2026-12-11
