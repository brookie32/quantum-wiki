---
title: "Fewer Qubits for Quantum Computation: Partial Strong-Disorder Renormalization before Variational Quantum Eigensolvers on Random Quantum Chains"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.18650"
summary: "arXiv:2612.18650v1 Announce Type: cross Abstract: Variational quantum eigensolvers on noisy processors are limited by the number of qubits and by circuit depth. For strongly disordered quantum chains,"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.18650v1 Announce Type: cross Abstract: Variational quantum eigensolvers on noisy processors are limited by the number of qubits and by circuit depth. For strongly disordered quantum chains, the strong-disorder renormalization group (SDRG) removes the strongest local terms one at a time by perturbation theory. We stop this procedure at a control ratio r_c and pass the remaining, shorter chain to the variational stage. We test this partial SDRG (pSDRG) on the random transverse-field Ising chain (up to 2048 sites) and the random Ashkin-Teller chain on its four-state Potts line (up to 256 qubits). The 90th percentile of the relative energy error decreases with chain length, while the fraction of qubits removed is nearly independent of it. At the strongest disorder studied, r_c = 8 removes 40% of the Ashkin-Teller qubits at a 90th-percentile error of 1.8 x 10^-4, where full SDRG errs by 1.4 x 10^-2. The leading error of a decimation, derived for both chains, predicts the error of each chain and, added to the energy, lowers the 90th-percentile error by a factor of 4.6 to 17. We also simulate 12-qubit chains at the strongest disorder, with angles optimized without noise and evaluated with depolarizing noise and error mitigation. With a Hamiltonian variational ansatz at equal depth, the reduced chains at r_c = 8 reach a median error equal to or below that of the full chains with one half to two thirds of the two-qubit gates; at these depths the ansatz is not converged on the full chains. For the Ising chain, with a circuit built from the SDRG clusters, the gain in accuracy is smaller, and pSDRG mainly saves gates.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.18650) | 2026-12-14
