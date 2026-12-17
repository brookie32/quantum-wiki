---
title: "Efficient Quantum Time Evolution of Burgers' and Navier-Stokes Equations via Tensor Networks"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26683"
summary: "arXiv:2612.26683v1 Announce Type: new Abstract: Simulating the nonlinear, non-unitary convection of fluid flow on quantum hardware is fundamentally hindered by exponential state preparation costs and "
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26683v1 Announce Type: new Abstract: Simulating the nonlinear, non-unitary convection of fluid flow on quantum hardware is fundamentally hindered by exponential state preparation costs and the incompatibility of convective advection with unitary quantum mechanics. We propose an end-to-end quantum algorithmic framework for the incompressible Navier-Stokes equations that addresses these bottlenecks, and we also validate many of its components. By utilizing a Matrix Product State (MPS) architecture with sequential Singular Value Decomposition (SVD) truncation, we bound global entanglement and reduce the circuit complexity of dense fluid state preparation. The core nonlinear evolution is developed and validated on the two dimensional Burgers' equation, where spatial derivatives are discretized, block-encoded as Matrix Product Operators (MPOs), and advanced via a Trotterized Linear Combination of Unitaries (LCU). To lift this scheme to a fully coherent Navier-Stokes solver, we enforce fluid incompressibility using the Harrow-Hassidim-Lloyd (HHL) algorithm for the pressure Poisson equation, which we test numerically and validate, and execute the fractional-step update through a purely coherent LCU state-addition circuit. Stabilized by Fixed-Point Amplitude Amplification (FPAA) to prevent exponential success probability decay, our proposed framework tracks convective nonlinearities and viscous dissipation across multiple time steps. This approach could achieve significant memory compression while controlling circuit depth, establishing a pathway for computational fluid dynamics on fault-tolerant quantum architectures, which becomes scalable conditional on developing a fast-forwarding algorithm and preconditioning of the pressure solve.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26683) | 2026-12-17
