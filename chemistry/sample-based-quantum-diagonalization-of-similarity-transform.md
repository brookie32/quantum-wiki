---
title: "Sample-Based Quantum Diagonalization of Similarity-Transformed Hamiltonians for Strongly Correlated Systems"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37285"
summary: "arXiv:2612.37285v1 Announce Type: new Abstract: Sample-based quantum diagonalization (SQD) uses a quantum processor to sample determinants from a correlated circuit and diagonalizes the Hamiltonian cl"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37285v1 Announce Type: new Abstract: Sample-based quantum diagonalization (SQD) uses a quantum processor to sample determinants from a correlated circuit and diagonalizes the Hamiltonian classically in the subspace they span. However, for strongly correlated systems both steps are limited. The circuits commonly used in SQD, unitary cluster Jastrow circuits with parameters taken from coupled-cluster amplitudes, return mostly the Hartree-Fock determinant, and the subspace needed for a given accuracy grows rapidly with the system size. We address both limitations with the transcorrelated (TC) similarity transformation of the Hubbard Hamiltonian, which leaves the spectrum unchanged and which we use at two values of its Jastrow parameter. A positive value spreads the state from which the circuit parameters are taken over more determinants, which enlarges the sampled space in a controlled way, while a negative value gives a compact Hamiltonian for the diagonalization. Since this Hamiltonian is not Hermitian, we extend SQD to non-Hermitian Hamiltonians, with a non-Hermitian solver in the sampled subspace and a configuration recovery based on the right eigenvector, so that SQD can also be applied to other non-Hermitian problems. On the same sampled determinants, the compact Hamiltonian gives a lower error in all our simulations and hardware runs, typically by an order of magnitude. The spread state needs about an order of magnitude fewer shots when sampled exactly and lowers the error by a similar factor with noiseless circuits at U/t=1. On IBM quantum processors with up to 44 qubits, TC-SQD lowers the error of standard SQD by one to three orders of magnitude for Hubbard rings with up to 22 sites and two-dimensional clusters with up to 18 sites. Both gains come without additional quantum resources, since the transformation changes only the parameters of the circuit and the Hamiltonian that is diagonalized classically.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37285) | 2026-12-23
