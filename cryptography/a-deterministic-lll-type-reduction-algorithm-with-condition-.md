---
title: "A Deterministic LLL-type Reduction Algorithm with Condition-Number-Free Bit Complexity"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3679"
summary: "Let B be a nonsingular nimes n integer matrix, with eta the bit length of its largest column norm. Zhou, Wang and Wang recently gave a deterministic bound widetilde{O}(n^{omega}(1+logkappa_{col}(B))) "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Let B be a nonsingular nimes n integer matrix, with eta the bit length of its largest column norm. Zhou, Wang and Wang recently gave a deterministic bound widetilde{O}(n^{omega}(1+logkappa_{col}(B))) for LLL-type reduction, governed by the optimally column-scaled condition number. It is far sharper on well-conditioned input than the O(n^{4+arepsilon}eta^{1+arepsilon}) of Neumaier and Stehle, but it measures the basis supplied rather than the lattice: over the integers logkappa_{col}(B) reaches Theta(neta), and even Z^n has bases attaining it. One call to a deterministic Hermite normal form replaces the condition number by a lattice invariant. Each off-diagonal entry of the Hermite form H is reduced below the diagonal entry of its own row, so the triangular estimate of Saruchi, Morel, Stehle and Villard applies with eta=1; since the pivots are positive integers it yields logkappa_{col}(H)lelog_2max_i H_{ii}+O(n) for every input. Running the algorithm of Zhou, Wang and Wang on H therefore costs widetilde{O}(n^{omega+o(1)}eta+n^{omega}(log_2max_i H_{ii}+n)), a bound in n and eta alone, with no condition number and no estimation step. The worst case of this bound is widetilde{O}(n^{omega+1+o(1)}eta), which is what the bound of Zhou, Wang and Wang already yields on arbitrary integer input at the same exponent omega; what is new is its sensitivity to the Hermite pivots. The two routes are incomparable, so dovetailing them gives a bound in min{logkappa_{col}(B),log_2max_i H_{ii}} that dominates both. On q-ary lattices --- those of SIS, LWE and NTRU --- every pivot divides q, and the cost is widetilde{O}(n^{omega+o(1)}eta) for any basis, a factor n^{1-o(1)} below the direct route on a badly presented one. We also show that the transform taking the input to the reduced basis can need Omega(n^3eta) bits where the basis itself needs O(n^2), and we isolate a pre-conditioning question whose answer would give widetilde{O}(n^{omega}eta).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3679) | 2026-12-30
