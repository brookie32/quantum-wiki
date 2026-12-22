---
title: "Mean-field quantum algorithm for the nonlinear lattice Boltzmann method"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26592"
summary: "arXiv:2612.26592v1 Announce Type: cross Abstract: Quantum computers can encode a flow field on N lattice nodes using only O(log N) qubits. A promising candidate for quantum computational fluid dynamic"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26592v1 Announce Type: cross Abstract: Quantum computers can encode a flow field on N lattice nodes using only O(log N) qubits. A promising candidate for quantum computational fluid dynamics is the lattice Boltzmann method (LBM) because of its mesoscopic formulation. Its collision is nonlinear, whereas quantum evolution is linear. Existing quantum LBM approaches therefore either restrict themselves to linear dynamics, such as advection-diffusion, or handle nonlinearity through truncated linearisation, intermediate measurements, or postselection. Carleman linearisation must truncate an infinite hierarchy of tensor powers and remains accurate only for weak nonlinearities. Hybrid schemes measure and re-encode at each time step, potentially compromising the quantum advantage. Postselected non-unitary collisions lose success probability at every step. We present a quantum algorithm that realises the full nonlinear collision, including the quadratic incompressible and cubic weakly compressible Boltzmann-equilibrium terms, over multiple time steps within a single quantum circuit. It builds on the mean-field embedding, which represents lattice-state dynamics through n linearly evolving replicas. Its first key element is equilibrium injection, which rotates amplitude from an equilibrium source into the stresses, controlled on the momentum state of partner replicas. The equilibrium is thus never evaluated but arises from the control probabilities. No information needs to be extracted between time steps, and the cost per time step grows only polylogarithmically in N. Its second key element is Richardson extrapolation in the number of replicas, which largely removes the remaining finite-n error. Gate-level simulations with up to 29 qubits and an emulator with up to 16 replicas confirm the algorithm's functionality for a one-dimensional benchmark. Extensions to two and three dimensions are outlined.



## Related
- [[an-end-to-end-quantum-algorithm-for-nonlinear-fluid-dynamics|An end-to-end quantum algorithm for nonlinear fluid dynamics with bounded quantum advantage]]
- [[efficient-treatment-of-non-linearity-in-quantum-computationa|Efficient Treatment of Non-Linearity in Quantum Computational Fluid Dynamics Using Hybrid Tensor Networks]]
- [[detailed-assessment-of-calculating-drag-force-with-quantum-c|Detailed assessment of calculating drag force with quantum computers: Explicit time-evolution precludes exponential advantage for nonlinear differential equations]]
- [[quantum-algorithms-for-computational-fluid-dynamics|Quantum Algorithms for Computational Fluid Dynamics]]
- [[an-efficient-explicit-implementation-of-a-quantum-algorithm-|An Efficient Explicit Implementation of a Quantum Algorithm with Quantum Advantage for Nonlinear Scalar Conservation Laws]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26592) | 2026-12-17
