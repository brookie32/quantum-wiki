---
title: "becgpp: a GPU spectral solver for ground states of trapped, rotating and self-gravitating condensates"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-cond-mat-quant-gas]
url: "https://arxiv.org/abs/2612.32304"
summary: "arXiv:2612.32304v1 Announce Type: new Abstract: We present becgpp, a GPU program for minimizing the Gross--Pitaevskii--Poisson energy with rotation, power-law trapping, two- and three-body contact ter"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32304v1 Announce Type: new Abstract: We present becgpp, a GPU program for minimizing the Gross--Pitaevskii--Poisson energy with rotation, power-law trapping, two- and three-body contact terms, and a user-selected long-range kernel: Newton 1/r in two or three dimensions, the planar logarithm, or the quasi-two-dimensional Newton kernel of a pancake of finite thickness. A preconditioned nonlinear conjugate-gradient method combines spectral kinetic and rotation operators with zero-padded free-space convolution, cell-averaged kernels and accurate self-cell averages. Returned states carry residual and virial diagnostics and, where applicable, a Thomas--Fermi reference. Analytic Gaussian and Landau-level checks test the operators; grid studies measure second-order convergence of the cell-averaged Newton and logarithmic kernels and of the trapped three-dimensional energy. Reference calculations reproduce the extrapolated Schrodinger-Newton energy to 10^{-4} and approach the Thomas--Fermi polytrope at strong repulsion. Non-rotating energies agree with an independently written imaginary-time solver to a few parts in 10^{10}; ten same-grid energies agree with a separate NumPy/SciPy L-BFGS calculation to better than 10^{-8}, while their stricter residual targets remain unattained. Examples cover vortex lattices, cubic--quintic droplets and trapped and free self-gravitating condensates. The contribution is a configurable implementation and verification workflow across these regimes. Configurations, versioned raw results and saved states accompany the program.

**Source:** [arXiv cond-mat.quant-gas](https://arxiv.org/abs/2612.32304) | 2026-12-22
