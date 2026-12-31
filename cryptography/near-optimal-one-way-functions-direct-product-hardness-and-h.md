---
title: "Near-Optimal One-Way Functions, Direct Product Hardness and Hash  Functions from iO and NP versus coNP"
date: "2026-12-31"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3715"
summary: "We show that the mild co-nondeterministic hardness assumption mathsf{NP}notsubset ext{i.o.}mathsf{coAM} (or mathsf{NP}notsubset ext{i.o.}mathsf{coNP}/mathsf{poly}) suffices to overcome several barrier"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

We show that the mild co-nondeterministic hardness assumption mathsf{NP}notsubset ext{i.o.}mathsf{coAM} (or mathsf{NP}notsubset ext{i.o.}mathsf{coNP}/mathsf{poly}) suffices to overcome several barriers in cryptographic constructions. Specifically, by combining this assumption with sub-exponentially secure indistinguishability obfuscation and sub-exponentially secure one-way functions, we build: (1) One-way functions with near-optimal security: for functions on n-bit inputs, polynomial-time adversaries successfully invert with probability at most 2^{n^epsilon}dot 2^{-n}. (2) One-way product functions (Holmgren-Lombardi, FOCS 2018) with near-optimal (close to 2^{-kn}) k-fold security. To our knowledge, these are the first cryptographic constructions showing the near-optimality of brute force algorithms under quantitatively standard (sub-exponential) assumptions. More generally, for any k-ary relation R defined on hash function outputs (y_1, ots, y_k), we prove that an obfuscated puncturable PRF is R-output intractable under the first two assumptions plus the assumption that mathsf{NP}[frac{1}{k}log(1/mu)]notsubset ext{i.o.}mathsf{coAM}, where mu = mu(R) = negl(n) denotes the sparsity of R and mathsf{NP}[ell] denotes mathsf{NP} with witness length restricted to ell = ell(n). As noted by Zhandry (CRYPTO 2016), the related assumption mathsf{NP}[omega(log n)]notsubset ext{i.o.}mathsf{BPP} is necessary for the desired conclusion. Finally, using the "permutable PRPs" of Shmueli and Zhandry (CRYPTO 2025), we give constructions that are (families of) permutations on {0,1}^n, and additionally assuming "pseudorandom obfuscation" (Branco et al, CRYPTO 2025), we give public-coin instantiations of the result.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3715) | 2026-12-31
