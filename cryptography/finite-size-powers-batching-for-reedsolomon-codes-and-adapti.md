---
title: "Finite-Size Powers Batching for Reed–Solomon Codes and Adaptive Soundness in WHIR"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3671"
summary: "Consider r+1 fixed words batched with coefficients 1,z,…,z^r for a uniform field element z. We count the seeds for which the mixture agrees with a Reed–Solomon codeword on a set of at least A position"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Consider r+1 fixed words batched with coefficients 1,z,…,z^r for a uniform field element z. We count the seeds for which the mixture agrees with a Reed–Solomon codeword on a set of at least A positions, yet some input has no fit on that same set. For dimension k and N distinct evaluation points, explicit integer tests bound the number of these exceptions to mutual correlated agreement by 2r(N-A+1) when 2A≤N+k and by r(N-A+1) when 2A>N+k. For four words of length 65,536 at dimension 2048, raising A from 33,792 to 33,793 cuts the bound from 190,470 to 95,232. Both counts are sharp on the evaluation subgroup over the degree-five extension of BabyBear. Suppose the four inputs on a smooth domain have no common fit on 33,792 positions. In our six-round public-coin WHIR game with two batches of 200 queries, every adaptive prover succeeds with probability at most 2(33/64)^{200}+238293/q, where q is the field size. This is at most 2^{-128} in six specified fields. Lean 4 verifies the counting bounds, the same-set equivalence, the game bound and attainment in 34 of 36 subgroup examples. A split cubic proves the other two cases analytically.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3671) | 2026-12-30
