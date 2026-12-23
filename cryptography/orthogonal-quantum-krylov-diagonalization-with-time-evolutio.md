---
title: "Orthogonal quantum Krylov diagonalization with time evolution and its relation to quantum phase estimation"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37649"
summary: "arXiv:2612.37649v1 Announce Type: new Abstract: Quantum Krylov diagonalization (QKD) is a candidate for ground-state energy estimation on early fault-tolerant quantum computers, but suffers from an il"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37649v1 Announce Type: new Abstract: Quantum Krylov diagonalization (QKD) is a candidate for ground-state energy estimation on early fault-tolerant quantum computers, but suffers from an ill-conditioned generalized eigenvalue problem. Orthogonal QKD (OQKD) overcomes this challenge by preparing orthonormal Lanczos vectors, at the price of a block encoding of the Hamiltonian H. In this paper we propose an implementation of OQKD in which the only quantum operation is the unitary propagator U=e^{-iau H}. Applied to U instead of H, the Lanczos construction is driven by the Szego recursion for orthogonal polynomials on the unit circle, with one complex expectation value per iteration. We call this approach orthogonal quantum Szego diagonalization (OQSD). Interestingly, we show that quantum phase estimation (QPE) can be related to an OQSD recursion evaluated as if the time-evolved states were orthonormal, and that its outcome probabilities depend on the same spectral moments as the Szego recursion. Practically, we show that a few iterations of OQSD can prepare a QPE initial state that reduces the total time of QPE by a factor of ten to a few hundred on a 14-site Hubbard chain and a 4imes6 J_1-J_2 model, without prior knowledge of the ground-state energy. OQSD and real-time QKD, which use the same propagator, are complementary: OQSD needs no threshold on small overlap-matrix eigenvalues and converges with shallower circuits, down to ground-state weights of 10^{-20}, with a number of shots that can approach the w_0^{-1} scaling of QPE, whereas real-time QKD needs fewer shots when the circuit depth is not limited.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37649) | 2026-12-23
