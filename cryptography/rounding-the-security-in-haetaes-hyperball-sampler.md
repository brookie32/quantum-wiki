---
title: "Rounding the Security in HAETAE’s Hyperball Sampler"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3515"
summary: "The HAETAE post-quantum signature scheme (CHES '24), a candidate for the forthcoming Korean digital signature standard, uses a uniform hyperball sampler in its fixed-point, constant-time implementatio"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

The HAETAE post-quantum signature scheme (CHES '24), a candidate for the forthcoming Korean digital signature standard, uses a uniform hyperball sampler in its fixed-point, constant-time implementation. This sampler is built on the rejection-sampling-based discrete Gaussian sampler of Rossi's doctoral thesis, combining a CDT-based layer for the most significant bits with uniformly sampled lower bits, and employing a polynomial approximation of the exponential function as the rejection criterion. In this work, we identify four gaps in the provable-security analysis of this sampler arising from the implementation's precision choices: in the exponential approximation, the CDT, the use of a discrete Gaussian in place of a continuous one, and the analysis of fixed-point arithmetic. We prove that, under four specific constraints, an implementation loses at most 3 bits of security with respect to the ideal, discretized HAETAE framework of Cheon et al. (CHES '24). We then resolve all four issues with explicit remedies that satisfy those constraints and leave key and signature sizes unchanged, and we provide the first fully rigorous end-to-end provable-security analysis of HAETAE's fixed-point implementation, using the Rényi divergence of orders a and infty (R_a and R_infty). Following our private disclosure, the HAETAE team has adopted all six of our changes, now deployed across HAETAE versions v1.2.0 and v1.2.1. The corrected reference and AVX2 implementations remain constant-time, and signing with the AVX2 implementation takes about 1.6 times as many cycles as the July 2024 AVX2 baseline. As a separate contribution, we provide a rigorous lower bound on the commitment min-entropy required by the proof of security for ideal-HAETAE.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3515) | 2026-12-21
