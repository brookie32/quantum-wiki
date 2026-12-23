---
title: "Quantum linear solvers for the Poisson equation: from query counts to Toffoli costs of a physical observable"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34074"
summary: "arXiv:2612.34074v1 Announce Type: new Abstract: Quantum linear-system algorithms are usually compared by the queries needed to prepare a solution state, which says little about the cost of computing a"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34074v1 Announce Type: new Abstract: Quantum linear-system algorithms are usually compared by the queries needed to prepare a solution state, which says little about the cost of computing a physical quantity. We benchmark three solvers with optimal query scaling (the discrete adiabatic quantum walk of Costa et al., Dalzell's kernel-reflection shortcut, and the Low--Su block-preconditioned QSVT solver) on finite-difference Poisson problems, and cost them end to end in logical Toffoli gates. At matched solution-state accuracy, the walk uses the fewest matrix queries on the one- and two-dimensional grids where all three were benchmarked. For m points per axis, our Laplacian block encoding costs O(log m) Toffolis per call. We bound the query cost of estimating a signed spatial average, including amplitude estimation and recovery of the solution norm. We also introduce a local box preconditioner and prove kappa_2(P_R)leq C[(m+1)/(R+1)]^2 for radius R. At R=3 it reduces the queries per signed whole-cube average by a factor of 17.8 on the 8^3 grid. The more expensive matrix oracle cancels this saving for left preconditioning; only a symmetry-compressed right-preconditioned form lowers the Toffoli count, by about a factor of two on the 16^2 grid. When both quantum and classical costs are projected under grid refinement, the crossovers with conjugate-gradient methods occur only at runtimes of days or longer per average, even under optimistic hardware assumptions.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34074) | 2026-12-22
