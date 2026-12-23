---
title: "Fault-Tolerant Quantum Chemistry in Contextual Subspaces"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35351"
summary: "arXiv:2612.35351v1 Announce Type: new Abstract: Accurate ground-state energies of strongly correlated molecules are often out of reach for classical methods and remain costly for fault-tolerant quantu"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35351v1 Announce Type: new Abstract: Accurate ground-state energies of strongly correlated molecules are often out of reach for classical methods and remain costly for fault-tolerant quantum algorithms. Reducing these costs is therefore essential for practical applications. The contextual subspace (CS) method projects a Hamiltonian onto a smaller subspace, lowering the resources needed to solve it on both classical and quantum hardware. The method has so far been developed for near-term quantum hardware. Here we extend it to the fault-tolerant setting, where it reduces the cost of block encodings and complements existing resource-reduction techniques. Cytochrome P450 is a natural application testbed, having been broadly adopted for assessing the circuit costs of quantum algorithms on future fault-tolerant hardware, with a sequence of works optimizing its resource estimates through low-rank Hamiltonian factorization and symmetry shifting that provide published figures against which to compare. We show that the CS method is compatible with heatbath CI and CCSD, and use these solvers to benchmark the quality of CS energies for active spaces of up to 101 spatial orbitals; we find the energy within a target active space can be matched by compressing a larger parent space below the size of the target, reducing the number of qubits needed. We apply block-invariant symmetry shifting to the CS Hamiltonians to further reduce the l1-norm, with an analysis of CS spectral ranges. Finally, we introduce contextual subspace double factorization (CS-DF), which exploits the block structure that stabilizers impose on the electron repulsion integrals. We estimate the resources required for qubitized phase estimation and show that, at matched energy, CS-DF requires fewer Toffoli gates and logical qubits than comparable double factorizations of the 58 spatial orbital model.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35351) | 2026-12-22
