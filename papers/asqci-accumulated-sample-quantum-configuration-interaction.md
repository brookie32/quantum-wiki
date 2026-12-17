---
title: "ASQCI: Accumulated Sample Quantum Configuration Interaction"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.27010"
summary: "arXiv:2612.27010v1 Announce Type: new Abstract: We introduce Accumulated Sample Quantum Configuration Interaction (ASQCI), a hybrid quantum-classical algorithm for ground-state energy estimation. Buil"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.27010v1 Announce Type: new Abstract: We introduce Accumulated Sample Quantum Configuration Interaction (ASQCI), a hybrid quantum-classical algorithm for ground-state energy estimation. Building on Quantum Selected Configuration Interaction (QSCI), our algorithm accumulates bitstrings from successive iterations of a depth-increasing variational ansatz, such as ADAPT, and uses them to define the subspace in which the Hamiltonian is classically diagonalized. Unlike Krylov sample-based quantum diagonalization, which accumulates samples from states generated through Hamiltonian time evolution, our algorithm avoids potentially deep Trotter circuits and takes a more direct path to the ground state. Leveraging the compactness of ADAPT circuits and retaining configurations sampled at shallower depths, ASQCI exploits the increased expressivity of deeper circuits while mitigating the impact of hardware noise. We establish sufficient conditions under which the ASQCI energy estimate converges to the ground-state energy with probability one, with the expected error after p ADAPT iterations scaling as O(e^{-cp} + 1 / p) for a constant c>0. We further establish conditions under which ASQCI achieves a lower expected energy error than QSCI applied to any individual circuit in the sequence under the same total shot budget. We identify two Hamiltonian families satisfying these conditions: a spin-1/2 model on a star network and a chain of weakly coupled H_2 molecules. Further, we prove that with depolarizing noise, there exists a minimum iteration p beyond which ASQCI produces a lower expected energy error than QSCI under the same shot budget, and we illustrate this advantage in noisy simulations for a variety of molecules.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.27010) | 2026-12-17
