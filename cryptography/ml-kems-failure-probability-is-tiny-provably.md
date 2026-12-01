---
title: "ML-KEM’s Failure Probability is Tiny, Provably"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3104"
summary: "The decryption failure probabilities stated for ML-KEM (FIPS~203) are heuristic: the ciphertext compression errors are treated as independent rounding errors of uniform values. We prove, in the (quant"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

The decryption failure probabilities stated for ML-KEM (FIPS~203) are heuristic: the ciphertext compression errors are treated as independent rounding errors of uniform values. We prove, in the (quantum) random oracle model and with no computational assumption, that every message chosen independently of the key pair fails with probability at most 2^{-138.93}, 2^{-164.86} and 2^{-174.96} for ML-KEM-512, -768 and -1024, and that the underlying encryption scheme is elta-correct with elta=2^{-137.93}, 2^{-163.86} and 2^{-173.96}. These bounds match the heuristic values up to one bit. We follow the approach of Qayyum and Bezzateev, extended by Duriez and Tommasini, who obtained a comparable bound for ML-KEM-768. Our main novelty is a simple treatment of the rare encryption randomness for which these approaches degrade. It gives the first bounds for ML-KEM-512 and -1024 within one bit of the heuristic values, through a short proof that is identical across parameter sets and whose numerical inputs are limited and efficient to compute. The bounds are formally verified in Lean~4, with every numerical fact checked by the Lean kernel.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3104) | 2026-11-28
