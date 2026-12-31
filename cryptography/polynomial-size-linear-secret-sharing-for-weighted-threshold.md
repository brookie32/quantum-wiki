---
title: "Polynomial-Size Linear Secret Sharing for Weighted Threshold Access Structures"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3681"
summary: "A secret sharing scheme allows a dealer to distribute a secret among a set of parties so that only authorized subsets can recover it. In a weighted threshold access structure, each party is assigned a"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

A secret sharing scheme allows a dealer to distribute a secret among a set of parties so that only authorized subsets can recover it. In a weighted threshold access structure, each party is assigned a weight, and a subset is authorized if its total weight reaches a given threshold. Despite the simplicity of these access structures, the share size of the best known information-theoretic schemes realizing them is either linear in the weights, which may be exponential in the number of parties n, or quasipolynomial in n. In this work, we prove that every weighted threshold access structure over n parties admits a linear secret sharing scheme with perfect correctness, perfect privacy, and polynomial share size. More precisely, for a one-bit secret, we show the existence of schemes with shares of O(n^5log^4(n+1)) bits. Moreover, given rational weights and a rational threshold, we show how to construct in polynomial time a scheme with a share size of O(n^8log(n+1)) bits. We complement these results with lower bounds that also apply to non-linear schemes. Namely, we present weighted threshold access structures for which every information-theoretic scheme has share size Omega(n) and total share size Omega(n^2). The best previously known lower bounds for these access structures were Omega(sqrt{n}) and Omegaleft(n^{3/2}right), respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3681) | 2026-12-30
