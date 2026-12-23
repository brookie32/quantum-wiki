---
title: "Efficient Trotter Term Ordering for Molecular Hamiltonians Using Perturbative Estimates"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36032"
summary: "arXiv:2612.36032v1 Announce Type: new Abstract: Trotterization approximates molecular time evolution by applying Hamiltonian-term exponentials in sequence. Because these terms generally do not commute"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36032v1 Announce Type: new Abstract: Trotterization approximates molecular time evolution by applying Hamiltonian-term exponentials in sequence. Because these terms generally do not commute, choosing a better ordering can reduce error at fixed Trotter order and step count. Simulation-driven search can find effective orderings, but evaluating each candidate requires a state-vector simulation whose cost grows exponentially with qubit count. We replace candidate simulations with perturbative objective scores derived from the leading ordering-dependent correction to the effective Hamiltonian. From the full leading-order state-error estimate Q, we develop two approximate scores. The diagonal score J_diag uses computational-basis diagonal energies to describe how correction amplitudes accumulate and cancel over time. The configuration-interaction score CI_diag captures the Hartree-Fock (HF) state's evolution within a small selected space before the correction. Both scores support incremental updates under term moves, allowing simulated annealing (SA) to evaluate candidates without full state-vector evolution. Across nine diatomic molecules with 4-20 qubits, J_diag SA with 100 proposals per nonidentity Pauli term achieves a median per-instance error reduction of about 8x relative to the best coefficient sort at first order, with second-order medians ranging from 1.6x to 16x across sizes at T=5. At 20 qubits, first-order J_diag SA takes a median of about two minutes per Hamiltonian, roughly 10^6 times faster than the estimated simulation-driven search cost at the same budget. At T=100, CI_diag^(2) SA, using HF plus two selected determinants, further reduces the median error by 1.2-1.9x relative to J_diag SA. These results demonstrate practical molecular term-ordering optimization at lower classical search cost.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36032) | 2026-12-23
