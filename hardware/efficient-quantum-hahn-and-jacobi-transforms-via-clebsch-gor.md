---
title: "Efficient Quantum Hahn and Jacobi Transforms via Clebsch-Gordan Coupling"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37284"
summary: "arXiv:2612.37284v1 Announce Type: new Abstract: We give quantum circuits for Clebsch-Gordan, Hahn, and Jacobi transforms whose gate and ancilla-qubit counts are polylogarithmic in all relevant input p"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37284v1 Announce Type: new Abstract: We give quantum circuits for Clebsch-Gordan, Hahn, and Jacobi transforms whose gate and ancilla-qubit counts are polylogarithmic in all relevant input parameters. The implied constants are independent of the input parameters. Clebsch-Gordan transform: Previous circuits either couple one spin-(frac12) at a time (arXiv:quant-ph/0407082) or pass through a Hahn circuit derived from an (SU(2)) Fourier transform (arXiv:2612.17727). We couple two arbitrary spins directly using coherent spin rotations and lowest-weight preparation. The circuit acts on superpositions of spin labels with gate count polylogarithmic in the spin sizes and the inverse error. Its inverse supplies the integer Hahn subroutine. For two same-sign (mathfrak{su}(1,1)) discrete-series factors with indices in (frac12mathbb Z_{>0}) held in registers, the inverse transform reduces to one call of the compact circuit. Hahn transform: A restriction of the inverse compact transform to a fixed total spin component, followed by a diagonal phase, gives the normalized Hahn transform at nonnegative integer parameters. Basis conversion from a nearby integer pair extends the transform to real (a,b>-1). Jacobi transform: For real (a,b>-1), a padded Hahn transform with a diagonal weight correction gives normalized Jacobi synthesis on equispaced grids with parameter-dependent endpoint offsets. The same circuit also approximates continuum Jacobi synthesis in (L^2) after embedding its output as weighted functions on the grid cells. Extensions and applications: Parameter reflection covers Hahn parameters (a,b<-L) in dimension (L+1). An exact reduction to effective parameters gives generalized Jacobi synthesis for all real indices. We also give circuits for fast-forwarding the Hahn spectral operator and synthesizing spherical harmonics on an equal-area grid.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37284) | 2026-12-23
