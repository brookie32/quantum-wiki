---
title: "Hessian Attacks on the Ma–Zhandry Multilinear Map"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3571"
summary: "We give polynomial-time attacks on Ma and Zhandry's basic multilinear map (TCC 2018) in their own plain-annihilation and weak CLT13 games. Both attacks use only legal zero-test queries. In the large-i"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

We give polynomial-time attacks on Ma and Zhandry's basic multilinear map (TCC 2018) in their own plain-annihilation and weak CLT13 games. Both attacks use only legal zero-test queries. In the large-input regime the plain-annihilation attack succeeds with certainty. The weak CLT13 attack succeeds with overwhelming probability given a sufficiently large pool and the initialization entropy condition of Ma and Zhandry. Their unoptimized pool estimate exceeds both thresholds. These results invalidate the weak-model evidence cited by Montgomery and Patranabis for the basic map in this regime. The key observation is that the Hessian of a read-ell, width-w vector-input branching program (VBP) with respect to one input vector has rank at most h=ell+2(w-1)(ell-1) for ellge2, independently of its dimension k. This refutes the vector-input branching program un-annihilatability assumption over Q for kge h+1, including kge w^2ell for w,ellge2. Our weak-game attack uses nh+1 original encodings for n CRT slots. Over prime fields of characteristic greater than ell, we also obtain a chosen-input distinguisher for scalar-output VBP families. Under additional sampling and size conditions we recover the factors of the CLT13 modulus in polynomial time. For a specified bounded encoder we distinguish SXDH and shifted-SXDH samples and recover NIKE keys.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3571) | 2026-12-23
