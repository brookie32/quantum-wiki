---
title: "Toward quantum simulation of holographic ground states: costs and limits of sample-based Krylov quantum diagonalization for the Maldacena-Qi model"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34347"
summary: "arXiv:2612.34347v1 Announce Type: cross Abstract: Sample-based Krylov quantum diagonalization (SKQD) is a hybrid method: a quantum computer samples bitstrings from time-evolved copies of a simple stat"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34347v1 Announce Type: cross Abstract: Sample-based Krylov quantum diagonalization (SKQD) is a hybrid method: a quantum computer samples bitstrings from time-evolved copies of a simple state, and a classical computer diagonalizes the Hamiltonian exactly in their span. It is efficient only if the ground state is concentrated on few bitstrings. We ask how many bitstrings are needed for the Maldacena-Qi model, two coupled Sachdev-Ye-Kitaev clusters of N Majorana fermions with random all-to-all interactions, whose ground state at large N and weak coupling is dual to an eternal traversable wormhole. Encoding each left-right pair of fermions in one qubit makes every bitstring a product of Majorana operators on one cluster, whose size is its number of ones. We prove that the minimal number of bitstrings capturing the ground state to fixed accuracy, a lower bound for SKQD, grows as e^{Nh(f)} to leading exponential order, where f is the mean size divided by N and h the binary entropy. The mean size is fixed by the correlation between partner fermions of the two clusters, which in the semiclassical regime measures the renormalized length of the wormhole. Thus, extit{the wormhole geometry directly controls the exponential sampling cost}. The regime where the gravitational description is cleanest is the hardest for SKQD, and the couplings where it is most practical lie outside it. Up to N=20, classical selected configuration interaction comes closer to the oracle subspace than emulated SKQD, so we claim no quantum advantage; nevertheless, the question remains open at Ngtrsim 40, beyond exact calculations. On the IBM superconducting processor (ibm_marrakesh), Krylov circuits barely beat random selection at N=8, while shallow, classically trained state-preparation circuits recover the dominant bitstrings at N=8 and 12.



## Related
- [[hamilton-zero-a-neural-tensor-network-foundation-model-for-g|Hamilton-Zero: A Neural Tensor-Network Foundation Model for Ground States of Arbitrary Quadratic Qubit Hamiltonians]]
- [[locally-optimized-variational-evolution-for-quantum-many-bod|Locally optimized variational evolution for quantum many-body systems]]
- [[scalable-nuclear-shell-model-calculations-on-noisy-quantum-c|Scalable nuclear shell model calculations on noisy quantum computers]]
- [[pauli-propagation-enables-fast-classical-simulation-of-stron|Pauli propagation enables fast classical simulation of strongly correlated quantum systems]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34347) | 2026-12-22
