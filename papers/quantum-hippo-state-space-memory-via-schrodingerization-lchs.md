---
title: "Quantum HiPPO State-Space Memory via Schrodingerization, LCHS, and QSVT: Exact Block-Encodings, Interaction-Picture Fast-Forwarding, and Honest Resource Limits"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26402"
summary: "arXiv:2612.26402v1 Announce Type: new Abstract: Structured State Space Models (SSMs) built on High-order Polynomial Projection Operators (HiPPO) compress long sequential histories via linear ordinary "
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26402v1 Announce Type: new Abstract: Structured State Space Models (SSMs) built on High-order Polynomial Projection Operators (HiPPO) compress long sequential histories via linear ordinary differential equations (ODEs), yet existing quantum SSM proposals wrap variational circuits around classical layers without dynamics-level complexity guarantees. We formulate the HiPPO memory ODE directly as a quantum linear-dynamics problem combining Schrodingerization, Linear Combination of Hamiltonian Simulation (LCHS), and Quantum Singular Value Transformation (QSVT). We prove that the scaled Legendre generator satisfies A = VTheta V - hat{N} = frac{1}{2}(I + K + vv^op), guaranteeing strict dissipativity (A + A^op succeq I) while revealing strong non-normality: rho(A) = N whereas |A|_2 = Theta(N^2). Using a Cuccaro ripple-carry adder and linear combination of unitaries (LCU), we construct and verify at the gate level an explicit block-encoding U_A on 2n + O(1) qubits with normalization alpha_A = 2N^2 - 1 (alpha_A/|A|_2 o pi), and prove a log-time reduction requiring evolution time ln L. For the Fourier variant (HiPPO-FouT), we resolve a 0.30-error closure pitfall via Dirichlet endpoint averaging (A_F = 2qq^op + D), prove linear norm |A_F|_2 approx 3.43,N, and fast-forward e^{-Dau} in O(n) gates. Finally, we establish an end-to-end resource ledger incorporating Holevo readout bounds, energy-capture post-selection ceilings p^star, classical ell_2-sampling dequantization, memory capacity vs. variational QRNNs, and genomic fingerprint benchmarks.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26402) | 2026-12-17
