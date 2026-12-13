---
title: "Efficient SIS^infty Algorithms with Fewer Columns"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3348"
summary: "We study ell_infty short integer solution (SIS) problem SIS^infty_{n,m,q,eta}. Recently, there has been a sequence of progress on efficient SIS^infty algorithms in quantum (Chen-Liu-Zhandry EUROCRYPT "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We study ell_infty short integer solution (SIS) problem SIS^infty_{n,m,q,eta}. Recently, there has been a sequence of progress on efficient SIS^infty algorithms in quantum (Chen-Liu-Zhandry EUROCRYPT '22) and classical (Kothari-O'Donnell-Wu STOC '26) settings. Their algorithms require m = O_q(n^{q/2eta}) column vectors. We present efficient classical deterministic algorithms for SIS^infty and its variants, which require fewer columns. - For the worst-case SIS^infty problem and a prime modulus, our algorithm requires m = 1+n(nlog q)^{lceillog(q/2eta)rceil} column vectors. - For the worst-case subset zero-sum problem and a prime modulus, our algorithm requires m = 1+n(nlog q)^{lceillog q rceil} column vectors. - For the average-case ISIS^infty problem, our algorithm requires m = 4n(nlog q)^{lceillog(q/2eta)rceil} column vectors. - For the average-case subset sum problem, our algorithm requires m = 4n(nlog q)^{lceillog q rceil} column vectors. A key ingredient of our new algorithm is a novel definition of *total inhomogeneous SIS^infty*. It is a variant of ISIS that guarantees solvability.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3348) | 2026-12-13
