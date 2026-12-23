---
title: "Symplectic Group-Algebra Quantum LDPC Codes Beyond the CSS Barrier"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.29199"
summary: "arXiv:2612.29199v2 Announce Type: replace Abstract: Low-overhead fault-tolerant quantum computation requires codes combining high encoding rate and large distance with low-weight parity checks. While "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.29199v2 Announce Type: replace Abstract: Low-overhead fault-tolerant quantum computation requires codes combining high encoding rate and large distance with low-weight parity checks. While structured high-rate quantum low-density parity-check (qLDPC) codes promise substantial savings, previous studies mainly focus on Calderbank-Shor-Steane (CSS) codes that separate checks into pure X and pure Z operators. Here, we show that omitting Y operators imposes an intrinsic check-overhead barrier. In contrast, balanced X, Y, and Z checks reduce the checks per qubit by up to 25% at fixed single-qubit syndrome weight, opening a high-rate regime inaccessible to CSS or any two-Pauli check construction. To access this regime, we construct symplectic group-algebra (SGA) codes by lifting base matrices over group algebras into commuting mixed-Pauli check matrices. We establish a sharp algebraic separation for these lifts: positive-rate abelian lifts of a fixed base shape are capped at code distance d = O(1), whereas non-abelian lifts achieve constant rate and linear distance k, d = Theta(n) strictly inside the CSS-inaccessible regime. With symmetry-guided search and our exact binary-symplectic distance certifier (PauliVise), we discover finite-length codes shrinking block lengths by up to 58% over CSS baselines (e.g., weight-6 [[72,12,8]], weight-10 [[236,61,22]], and weight-12 [[294,148,12]]) at design rates up to 2/3. Finally, time-reversed bare-ancilla schedules exploit three-Pauli mixing to suppress hook errors, preserving full circuit distance up to d = 14. In circuit-level memory simulations decoded by our GPU decoder (PauliSieve), weight-6 [[240,40,12]] and weight-8 [[196,50,14]] achieve logical error rates of 2.5 imes 10^{-12} and 9.1 imes 10^{-13} at p = 10^{-3}. These results establish native non-CSS group-algebra codes as a practical framework for ultra-low-overhead fault-tolerant quantum computing.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.29199) | 2026-12-22
