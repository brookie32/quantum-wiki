---
title: "Reed-Solomon List Size Bounds Beyond the Johnson Radius and Shorter Proofs for Multilinear Polynomial Commitments"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3544"
summary: "We give explicit bounds on the list size of Reed-Solomon (RS) codes and interleaved RS codes beyond the Johnson radius at finite code lengths. Our bounds hold for arbitrary sets of distinct evaluation"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We give explicit bounds on the list size of Reed-Solomon (RS) codes and interleaved RS codes beyond the Johnson radius at finite code lengths. Our bounds hold for arbitrary sets of distinct evaluation points over fields of sufficiently large characteristic. At code length n = 2^{24}, we improve the list decoding radius by 1.17 to 7.23 percentage points over our instantiations of the bounds of Dao, Kominers and Thaler (ePrint 2026). We also give a uniform bound across code lengths that strictly improves upon both first-order DKT bounds over an interval of code rates. Using these bounds, we construct Sift, a transparent multilinear polynomial commitment scheme that requires neither mutual correlated agreement nor a list-decoding algorithm and achieves round-by-round knowledge soundness with straight-line extraction. By adopting the rate-reduction technique of WHIR (EUROCRYPT 2025), Sift achieves O(N log N) commit and open times, O(lambda log N loglog N) proof size and verification time for security parameter lambda and an m-variable multilinear polynomial with N = 2^m coefficients. For 100-bit security and initial rate 1/2 over the Goldilocks field F_{2^{64}-2^{32}+1} at m = 24, Sift commits and opens in 78.10 s, verifies in 2.60 ms on 32 threads, and produces a 135.90 KiB proof.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3544) | 2026-12-22
