---
title: "An Index-Based Number Field Sieve for Integer Factorization"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3085"
summary: "We present a one-sided Number Field Sieve (NFS) for factoring composite integers n by exploiting the equation-order index [OK : ZZ[alpha]] inside a single algebraic number field K = QQ(alpha) ong QQ[x"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

We present a one-sided Number Field Sieve (NFS) for factoring composite integers n by exploiting the equation-order index [OK : ZZ[alpha]] inside a single algebraic number field K = QQ(alpha) ong QQ[x]/(f), eliminating the rational side and the two-sided resultant gluing of the classical NFS. Smooth linear elements a - balpha in ZZ[alpha] are combined via FF_2 linear algebra into a global square eta = gamma^2 in ZZ[alpha] with gamma in OK. At each unramified odd prime p dividing the index once, gamma lands outside ZZ_p[alpha] (so p divides the denominator of gamma written in the power basis 1,alpha,ots,alpha^{d-1}) with probability roughly 1/2, independently across primes. Whenever gamma lies in ZZ_p[alpha] for some prime factors of n and outside it for others, we can split n without computing OK.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3085) | 2026-11-27
