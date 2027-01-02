---
title: "GI-Qlapoti: Improved Ideal-to-Isogeny Translation with Gaussian Integer Coefficients"
date: "2026-12-31"
updated: "2027-01-02"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3725"
summary: "Translating quaternion ideals into isogenies plays a central role in both key generation and signing in SQIsign. We propose Gaussian Integer Qlapoti (GI-Qlapoti), a faster algorithm for ideal-to-isoge"
last_verified: "2027-01-02"
review_by: "2027-04-02"
stale: false
---

Translating quaternion ideals into isogenies plays a central role in both key generation and signing in SQIsign. We propose Gaussian Integer Qlapoti (GI-Qlapoti), a faster algorithm for ideal-to-isogeny translation. We generalize Qlapoty's coefficient pair ((lambda, lambda)) to ((lambda r, lambda s)), where (r) and (s) are Gaussian integers. A change of variables reduces the norm equation to solving a linear congruence and representing a residual (Z) as a sum of two squares. Both steps depend on (r) and (s) only through their total norm (D), which replaces the fixed factor 2 in Qlapoty. Choosing (D) appropriately increases the probability that (Z > 0), so GI-Qlapoti tests fewer values of (lambda) on average. We take (D) to be a product of distinct primes congruent to 3 modulo 4 and defer the choice of ((r, s)) until a representation is found. We prove that for every such representation, we can choose ((r, s)) so that reversing the change of variables yields Gaussian integer coefficients and hence a solution to the original norm equation. We also provide a C implementation of GI-Qlapoti and compare it with Qlapoti, Qlapoti+ and Qlapoty in SQIsign 3.0. At NIST levels I, III and V, the fraction of trials with (Z > 0) is 100%, 98.36% and 99.47% for GI-Qlapoti versus 55.96%, 9.30% and 14.50% for Qlapoty. GI-Qlapoti reduces the mean number of retries per ideal by 83.93%, 97.28% and 96.01%, respectively. The norm-equation solver achieves speedups of (1.838imes), (5.860imes) and (3.161imes) over Qlapoty. For ideal-to-isogeny translation, the speedups over Qlapoty are (1.047imes), (1.372imes) and (1.167imes) for standard GI-Qlapoti and (1.652imes), (2.160imes) and (1.810imes) for the optimized implementation. For one KeyGen and one Sign combined, the speedups are (1.033imes), (1.212imes) and (1.094imes) for standard GI-Qlapoti and (1.340imes), (1.561imes) and (1.381imes) for optimized GI-Qlapoti.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3725) | 2026-12-31
