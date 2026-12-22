---
title: "Cross-Correlation Attack on Rhyme Signature Scheme"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3505"
summary: "Rhyme is a lattice-based Fiat-Shamir signature scheme inspired by the G+G construction. It introduces a strategy called Convolution of Constant Counts (3C) for sampling the mask vector. This method ex"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Rhyme is a lattice-based Fiat-Shamir signature scheme inspired by the G+G construction. It introduces a strategy called Convolution of Constant Counts (3C) for sampling the mask vector. This method exploits the convolution of a fixed number of symmetric random variables to obtain marginal distributions for the response coefficients that are independent of the secret key. This approach aims to reduce signature size and simplify implementation compared with the Gaussian convolution used in G+G. In this paper, we present a statistical key-recovery method targeting the first version of Rhyme, published on the IACR Cryptology ePrint Archive [2025/1350]. The method exploits secret-dependent correlations between response coefficients that are not visible in their individual marginal distributions. We define a challenge-weighted cross-correlation statistic using products of coefficients aligned according to negacyclic multiplication. Assuming a uniform challenge independent of the mask and independently sampled auxiliary signs, we prove that the expectation of this statistic, before norm filtering, equals the targeted coefficient of the main signing secret. We evaluate the recovery method on accepted responses generated under the same sampling assumptions. For each of the three Rhyme parameter sets, our Python implementation recovers the main signing secret for all ten tested keys using a fixed budget of accepted responses. We report the signature budgets used and the recovery times, and discuss whether our method applies to the version submitted to NGCC.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3505) | 2026-12-21
