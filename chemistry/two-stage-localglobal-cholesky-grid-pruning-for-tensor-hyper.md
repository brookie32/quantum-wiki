---
title: "Two-Stage Local/Global Cholesky Grid Pruning for Tensor Hypercontraction"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.32333"
summary: "arXiv:2612.32333v1 Announce Type: new Abstract: Least-squares tensor hypercontraction (LS-THC) compactly approximates the two-electron repulsion integral (ERI) tensor by fully separating all four orbi"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32333v1 Announce Type: new Abstract: Least-squares tensor hypercontraction (LS-THC) compactly approximates the two-electron repulsion integral (ERI) tensor by fully separating all four orbital indices, but its accuracy and cost depend critically on the real-space grid. The need for quadrature in density functional theory has led to numerous standardized molecular grids. Unfortunately, these are much denser than required by LS-THC. Cholesky-based pruning of a "parent" grid can identify redundant grid points to be removed, but direct application to dense molecular grids is computationally and memory intensive and poorly suited to efficient GPU execution. We introduce a two-stage local/global GPU strategy: a strictly greedy local stage prunes atom-centered grid blocks independently, and a panelized global stage then selects the final molecular grid from the locally retained points. Local pre-pruning lowers global-stage peak memory by about 30% and improves its robustness to panel size. We show that this pruning retains the accuracy of the parent grid. In cc-pVDZ glycine benchmarks, the protocol reduces the grid from roughly 1000 to about 300 points per atom while retaining chemical accuracy for restricted Hartree-Fock and second-order Moller-Plesset perturbation theory. Relative to the unpruned dense parent grid, pruning reduces total RHF and MP2 processing times by factors of up to 17x.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.32333) | 2026-12-22
