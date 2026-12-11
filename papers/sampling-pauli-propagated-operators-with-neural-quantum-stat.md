---
title: "Sampling Pauli-Propagated Operators with Neural Quantum States: Real-Time Correlations and Excitation Spectra of 2D Quantum Magnets"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17286"
summary: "arXiv:2612.17286v1 Announce Type: new Abstract: The excitation spectrum of a quantum magnet, which neutron scattering measures, follows from its real-time ground-state spin correlations. Computing the"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17286v1 Announce Type: new Abstract: The excitation spectrum of a quantum magnet, which neutron scattering measures, follows from its real-time ground-state spin correlations. Computing these correlations in 2D is hard because it requires both an accurate correlated ground state and its time evolution. Quantum Monte Carlo (QMC) has a sign problem for frustrated magnets and yields only imaginary-time data, while matrix-product states (MPS) are limited by entanglement across the lattice width. Neural quantum states (NQS) describe frustrated ground states well but accumulate errors when evolved in time. We introduce PP-NQS, which splits the problem: Pauli propagation (PP), developed for quantum-circuit simulation, evolves the spin operator, while an NQS represents the ground state and is never evolved. The two are joined by a Monte Carlo average that needs only ratios of NQS amplitudes. Because Pauli strings that flip the same spins share one ratio, the network is evaluated once per group of strings rather than once per string, reducing the number of evaluations significantly. For the exact operator, the per-sample variance of this estimator is at most one at all times, however many strings the operator contains. Because the NQS is exactly translation invariant, one propagated operator yields every momentum. For sign-problem-free models (lattices of up to 900 spins for critical transverse field Ising model), PP-NQS follows published QMC and neural-network results, including the few-percent zone-boundary dip of the square Heisenberg lattice. For the frustrated J1-J2 model at J2/J1 = 0.5, it follows the exact real-time signal of the 6x6 lattice and recovers the known gap at M on 10x10 lattice beyond the reach of exact diagonalization and QMC.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17286) | 2026-12-11
