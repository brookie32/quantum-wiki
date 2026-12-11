---
title: "Benchmarking of Quantum Linear System Algorithms for Computational Fluid Dynamics in Aerospace Engineering"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16714"
summary: "arXiv:2612.16714v1 Announce Type: new Abstract: Quantum computing for computational fluid dynamics (CFD) has become an active research topic due to its potential to accelerate CFD simulations, especia"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16714v1 Announce Type: new Abstract: Quantum computing for computational fluid dynamics (CFD) has become an active research topic due to its potential to accelerate CFD simulations, especially of high-Reynolds-number (Re) turbulent flows that remain intractable classically. In particular, quantum linear system algorithms (QLSAs) have been projected to offer an exponential speed-up in comparison to linear or polynomial scaling for classical solvers. In this work, we benchmark QLSAs within a hybrid quantum classical CFD workflow in which the linear system arising from the implicit discretization of the Euler equations is solved at every iteration of a nonlinear (Newton) loop, with the goal of establishing a credible and reproducible benchmark of industrial utility. Two algorithms are considered: the canonical Harrow Hassidim Lloyd (HHL) algorithm and LuGo, an optimized quantum phase estimation (QPE) implementation that reduces the cost of constructing the QPE block of HHL. The benchmark is the supersonic flow in a 1D divergent nozzle, solved on ideal statevector and finite-shot simulators. HHL reproduces the classical solution, but about 100k shots are needed to reach 2% relative error, and the matrix condition number, which grows with the CFL number, governs circuit cost, accuracy, and trial-to-trial variability. LuGo delivers 28-56x end-to-end speed-ups over baseline HHL with no loss of accuracy or fidelity, and a structured rewrite of its QPE circuit reduces the depth by about another order of magnitude, yet the resulting circuits remain too deep for current quantum hardware. We also discuss how the evolving quantum software stack affects benchmark reproducibility and identify key improvements required before QLSAs can accelerate industrial CFD in the noisy intermediate-scale quantum (NISQ) era.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16714) | 2026-12-11
