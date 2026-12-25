---
title: "Average-Case Hardness of Planted k-XOR and k-SUM in AC^0 with Applications to Fine-Grained Cryptography"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3588"
summary: "We study the circuit size needed to distinguish a uniform list of n strings of m bits each from one with a planted k-XOR or k-SUM solution. We choose k positions uniformly at random and sample the lis"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

We study the circuit size needed to distinguish a uniform list of n strings of m bits each from one with a planted k-XOR or k-SUM solution. We choose k positions uniformly at random and sample the list uniformly subject to the chosen entries having zero XOR or zero sum modulo 2^m, respectively. For every fixed depth d and growing k=n^{o(1)}, circuits of size at most n^{c_d k} have advantage at most n^{-c_d k} for some c_d>0. This holds for every m and both parities of k. At m=lceil 2klog nrceil, it gives unconditional worst-case lower bounds of n^{Omega_d(k)} for both problems, including k-XOR for even k. For m=n and k=lceil(log n)^2rceil, the planted distribution on n^2 bits is exactly (k-1)-wise independent and fools AC^0 at every fixed depth, answering a question of Degwekar, Vaikuntanathan and Vasudevan (DVV). The bound holds even when one planted position is public. For k-XOR, this proves DVV's sparse-secret assumption. Combining two of their constructions gives perfectly correct public-key encryption in AC^0 with unconditional IND-CPA security against depth-d circuits of size up to 2^{eta_d(loglambda)^3}, where lambda is the security parameter and eta_d>0 depends only on the fixed depth d.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3588) | 2026-12-23
