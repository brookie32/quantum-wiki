---
title: "Fast Exact Gaussian Elimination and LU Decomposition over the Integers"
date: "2026-12-31"
updated: "2027-01-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3719"
summary: "We determine the worst-case bit complexity of explicit LU decomposition over the integers up to polylogarithmic factors. For an nimes n matrix with b-bit entries, we compute both reduced rational and "
last_verified: "2027-01-01"
review_by: "2027-04-01"
stale: false
---

We determine the worst-case bit complexity of explicit LU decomposition over the integers up to polylogarithmic factors. For an nimes n matrix with b-bit entries, we compute both reduced rational and fraction-free factors deterministically in widetilde{O}(n^3b) bit operations using classical matrix multiplication. For comparison, scalar fraction-free elimination costs widetilde{O}(n^4b), and direct modular recovery with fast integer matrix multiplication gives a bound of widetilde{O}(n^{13/4+o(1)}b) once the pivot order is known. The lower bound is robust. For every bge 1 and nge rge 128, some rank-r input forces each rational factor to occupy Omega(nr^2b) bits under every valid row and column pivot order and every invertible rational diagonal rescaling. We count separately written entries in lowest terms. For positive definite inputs and bge 2, exact Cholesky decomposition in the given order also has worst-case bit complexity widetilde{Theta}(n^3b). We encode each entry by its sign and reduced square. The lower bound holds even for matrices with at most four nonzeros per row and spectral condition number below ten. Let H_{ff} be the maximum of b and the entry bit lengths of the fraction-free factors L,U in the pivot order chosen by modular elimination. Without knowing H_{ff}, we compute both forms in widetilde{O}_{arepsilon}(n^{9/4+arepsilon}H_{ff}) bit operations for every fixed arepsilon>0. This matches the integer matrix multiplication bound when H_{ff}=widetilde{O}(b). At unknown rank r the cost is widetilde{O}((n^{2+o(1)}+nr^2)b). We attain widetilde{O ((n^2+nr^2)b) outside a narrow range near sqrt{n}, and at every rank when leading squares capture enough of the rank of the corresponding rows and columns. This includes all semidefinite inputs and certain low-rank perturbations. For arbitrary matrices, attaining this bound at all ranks is equivalent to verifying nimes k by kimes n integer products in widetilde{O}((n^2+nk^2)b) bit operations for every 1le kle n.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3719) | 2026-12-31
