---
title: "Scaling up auxiliary field quantum Monte Carlo based on coupled cluster trial wave functions"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.34822"
summary: "arXiv:2612.34822v1 Announce Type: new Abstract: We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34822v1 Announce Type: new Abstract: We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD). By compressing the doubles amplitudes, we reduce the computational cost scaling from O(N^5) to O(N^4) per sample, where N is the system size. Sampling the local energy contributions further reduces the computational cost, particularly for larger basis sets. Together, compression and sampling yield speedups approaching an order of magnitude and substantially reduce memory requirements. We also mitigate size-extensivity errors by combining a configuration interaction singles and doubles guiding wave function with a recently proposed perturbative energy estimator, making the approach more suitable for large systems. We demonstrate the accuracy of this black-box approach on the W4-17 thermochemical benchmark set, obtaining a root mean square error of 0.48 kcal/mol in atomization energies. We also characterize the empirical computational scaling using polyene dimers. Finally, we calculate the energy difference between two C_{60} isomers in a triple-zeta basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.34822) | 2026-12-22
