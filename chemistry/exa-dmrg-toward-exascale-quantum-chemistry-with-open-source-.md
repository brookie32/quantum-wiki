---
title: "exa-dmrg: Toward exascale quantum chemistry with open-source DMRG, from a single CPU core to hundreds of GPUs"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-quant-ph]
url: "https://arxiv.org/abs/2611.41837"
summary: "arXiv:2611.41837v2 Announce Type: replace-cross Abstract: The density matrix renormalization group (DMRG) is the method of choice for large active spaces in strongly correlated molecules. We present e"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2611.41837v2 Announce Type: replace-cross Abstract: The density matrix renormalization group (DMRG) is the method of choice for large active spaces in strongly correlated molecules. We present exa-dmrg, an open-source DMRG program that scales to hundreds of GPUs or thousands of CPU cores. The accuracy of DMRG is set by the bond dimension D, and on GPUs the largest affordable D is usually limited by device memory. exa-dmrg is designed around this limit: the largest tensors are distributed across the GPUs, intermediates are formed on the fly rather than stored, and at every step the program decides which data reside on the GPUs, in host memory, or on disk. Nearly all computation is cast as batched matrix multiplications, which GPUs execute most efficiently. We demonstrate the scaling with ground-state calculations on both nitrogenase cofactors in established complete active space (CAS) models. The FeMo cofactor is treated in a (113,76) CAS with spin adaptation at D = 10,000 SU(2) multiplets; on 256 GPUs a sweep takes about an hour even with tight thresholds, so a fully converged calculation completes in under a day. The P-cluster is treated in a (114,73) CAS with U(1) symmetry at D = 28,000 on 512 GPUs, where exa-dmrg sustains 12.2 PFLOPS in the matrix-vector products and 9.6 PFLOPS over a full sweep, 12x and 40x the highest throughputs previously reported for DMRG (Xiang et al. 2024, doi:10.1021/acs.jctc.3c01228; Menczer et al. 2024, doi:10.1021/acs.jctc.4c00903). We also compute reactant and transition-state energies for the cytochrome P450 mediated hydroxylation of warfarin, a classic case of drug metabolism, in active spaces of up to 100 orbitals. Beyond ground states, exa-dmrg provides excited states, reduced density matrices, orbital entanglement measures, leading Slater determinants, and orbital optimization (DMRG-CASSCF), all accessible through a Python interface, directly or as an active-space solver in PySCF.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2611.41837) | 2026-12-11
