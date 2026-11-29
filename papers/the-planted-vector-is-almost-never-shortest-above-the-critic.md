---
title: "The planted vector is almost never shortest above the critical density: the 'almost no' half of the Lagarias–Odlyzko sharpness conjecture"
date: "2026-11-28"
updated: "2026-11-29"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3090"
summary: "Lagarias and Odlyzko (1985) attack a subset-sum instance (a,M), M=sum_i e_i a_i with ein{0,1}^n, by computing a shortest nonzero vector of a lattice L(a,M) that contains the planted vector (e,0), and "
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

Lagarias and Odlyzko (1985) attack a subset-sum instance (a,M), M=sum_i e_i a_i with ein{0,1}^n, by computing a shortest nonzero vector of a lattice L(a,M) that contains the planted vector (e,0), and repeat this with the complementary target. For weights drawn uniformly from [1,2^{n/d}]^n they proved that, for each planted vector of weight at most n/2, the planted vector is the shortest one for almost all weights when d1/c_0 there is elta>0 such that for all but a vanishing fraction of the weight vectors ain[1,lfloor 2^{n/d}rfloor]^n, no 0/1 vector e of weight at least (1/2-elta)n makes (e,0) a shortest nonzero vector of L(a,sum_i e_i a_i), even when ties are counted as shortest. More precisely, for every arepsilon>0 there is elta=elta(arepsilon)>0 such that for almost all a the lattice contains at least 2^{(c_0-1/d-arepsilon)n} integer relations strictly shorter than (e,0), simultaneously for all e of weight at least (1/2-elta)n. Consequently, even with an exact shortest-vector oracle, for almost all a neither run of the attack returns the planted vector, simultaneously for all e with |sum_i e_i-n/2|leelta n; in particular the oracle attack misses the planted solution for almost all pairs (a,e). Together with the argument of Lagarias and Odlyzko, this identifies 1/c_0 as the critical density of the oracle version of the attack. The proof is a second-moment count of short relations from a type class at the saddle point of the theta function, combined with a discrete local limit theorem. The main theorem and its quantitative form are formalized in Lean 4 with Mathlib.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3090) | 2026-11-28
