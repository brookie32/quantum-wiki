---
title: "Fast Entanglement Spectroscopy Algorithm for Quantum Computers"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36851"
summary: "arXiv:2612.36851v1 Announce Type: new Abstract: Entanglement is a central diagnostic of quantum many-body states, but measuring it on quantum hardware is costly because it is a nonlinear function of t"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36851v1 Announce Type: new Abstract: Entanglement is a central diagnostic of quantum many-body states, but measuring it on quantum hardware is costly because it is a nonlinear function of the state. We introduce a fast quantum algorithm that extracts multiple Renyi entanglement entropies S_n from a single circuit, for states prepared by a known unitary U, the standard setting of digital quantum simulation. Applying the inverse U^agger turns the moments Tr,rho_A^n into return probabilities, so that entropies are obtained by counting a single outcome rather than by averaging an observable. For odd n, the required number of shots scales as e^{(n-1)S_n}, independently of the number of qubits N, and is quadratically smaller than in swap-test protocols; all lower odd orders come at no extra cost. For even n, the same run yields S_n at shot cost comparable to the best available swap test, but additionally yields all odd orders up to 2n-1 without extra cost. This gives efficient and tomography-free access to properties of the entanglement spectrum, including its Renyi non-flatness, as a witness of non-local magic. A qubit-efficient variant runs on a fixed 2N qubits for any odd order, with an effective depth between reset and measurement of at most four times that of U. On a superconducting processor, we measure S_2 and S_3 of 30-qubit GHZ states across a symmetric bipartition and extract the non-flatness in dual-unitary and Heisenberg XXZ brickwork dynamics, establishing the algorithm as practical on present-day hardware.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36851) | 2026-12-23
