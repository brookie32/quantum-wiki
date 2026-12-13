---
title: "Hardness of Approximating the Shortest Vector in Cyclotomic Modules"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3308"
summary: "We prove that Euclidean mathsf{GapSVP} is deterministically mathsf{NP}-hard on free modules of any fixed rank rge 2 over the prime-conductor cyclotomic rings Z[zeta_q] within length factor 1+c/log^2 n"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We prove that Euclidean mathsf{GapSVP} is deterministically mathsf{NP}-hard on free modules of any fixed rank rge 2 over the prime-conductor cyclotomic rings Z[zeta_q] within length factor 1+c/log^2 n, where n=q-1 is the degree of the ring and c>0 is absolute. This gives the first hardness of approximation for Euclidean Module-mathsf{GapSVP} over a fixed standard cyclotomic ring family. Previously, only exact hardness was known. The same reduction yields the corresponding approximation hardness for mathsf{GapCVP} on principal ideals of Z[zeta_q]. Our central contribution is a transfer theorem that separates the algebra and geometry of cyclotomic modules from the combinatorics of approximation. Because multiplication by zeta_{q} acts as a cyclic shift on coefficients, the quadratic form on the target slice of the module is translation-invariant on a cycle. We formalize this constraint as normalized masked cyclic cut—a cut problem on a subset of s occupied sites in Z_ell with symmetric displacement weights summing to at most one—and show that every additive gap Deltage 1 transfers in deterministic polynomial time, losing only a constant factor in the relative gap, to a Euclidean length factor 1+Omega(Delta/s) for rank-two Module mathsf{GapSVP} over Z[zeta_q]. Reaching constant-factor Module-GapSVP hardness thus reduces to obtaining a linear additive gap for normalized masked cyclic cut. Finally, we prove the cut problem deterministically mathsf{NP}-hard with additive gap Omega(s/log^2 s) by routing a bounded-degree hard instance through Benes networks placed at Sidon-tagged layers so that every displacement decodes uniquely, and show that no reweighting of these routed paths can improve this bound.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3308) | 2026-12-11
