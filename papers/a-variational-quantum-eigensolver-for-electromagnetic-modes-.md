---
title: "A Variational Quantum Eigensolver for Electromagnetic Modes in Cold-Plasma-Filled Waveguides"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26737"
summary: "arXiv:2612.26737v1 Announce Type: new Abstract: We develop a variational quantum eigensolver (VQE) formulation for electromagnetic cutoff modes in cold, magnetized, inhomogeneous plasmas: the eigenmod"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26737v1 Announce Type: new Abstract: We develop a variational quantum eigensolver (VQE) formulation for electromagnetic cutoff modes in cold, magnetized, inhomogeneous plasmas: the eigenmodes at which the propagation constant along the guide vanishes, marking the transition from propagating to evanescent waves. For ordinary (O) modes the electron density enters as a position-diagonal potential. For extraordinary (X) modes we keep the full inverse transverse dielectric tensor, derive the boundary condition at a conducting wall, and obtain a Hermitian operator whose frequency-dependent coefficients make the eigenproblem nonlinear. Because the X-mode operator depends on the frequency being sought, we guess a frequency, compute the corresponding eigenvalue with VQE, and repeatedly halve an interval known to contain the solution until the eigenvalue and the guessed frequency agree. In noiseless statevector simulations with a Gaussian density profile, VQE frequencies match the discrete classical references to within 6x10^-4 % for the first three O and X modes. Field residuals for those modes are at most 0.93% and 0.75%, respectively, and at most 1.9% throughout the scans. The results establish the accuracy and convergence requirements of the formulation in ideal statevector simulations, while finite-shot measurement costs, hardware noise and computational resource scaling remain to be assessed.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26737) | 2026-12-17
