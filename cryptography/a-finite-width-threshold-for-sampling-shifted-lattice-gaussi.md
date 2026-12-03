---
title: "A Finite-Width Threshold for Sampling Shifted Lattice Gaussians"
date: "2026-11-30"
updated: "2026-12-03"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3130"
summary: "For an integer vector with density proportional to exp[-pi(z-c)^TR(z-c)], suppose every diagonal entry of the precision matrix R is at least A>0 and every absolute off-diagonal row sum is at most j. W"
last_verified: "2026-12-03"
review_by: "2027-03-03"
stale: false
---

For an integer vector with density proportional to exp[-pi(z-c)^TR(z-c)], suppose every diagonal entry of the precision matrix R is at least A>0 and every absolute off-diagonal row sum is at most j. We derive a sharp worst-case computational threshold j_*(A)=1/(2pi v_A), where v_A is the variance of a one-dimensional discrete Gaussian of precision A at a half-integer centre. At and below the threshold, a polynomial-time algorithm samples to total variation error 2^{-p} for arbitrary rational centres and approximates the log partition function. Above it, a polynomial-time sampler with constant error 1/4 implies RP=NP. For every fixed au>0 there is a fixed width at which this hardness persists at c={f1}/2 on bases of Gram condition number below 1+au. A theta-product identity identifies the maximum one-site variance, and the same variance governs when a block of integer spins develops two phases. We couple block means on a cubic graph and control the effect of atypical blocks on the free energy per vertex. The same threshold extends to a supplied diagonal majorant with bounded spectral distance and to estimating specified parity-coset probabilities. On an explicit family of prime-modulus lattices with a public basis, the algorithm samples every syndrome fibre below smoothing to TV error 2^{-p}. On one such family, a basis order fixed by the public matrix gives one-pass randomized nearest plane TV distance tending exponentially to one, uniformly in the centre and syndrome.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3130) | 2026-11-30
