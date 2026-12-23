---
title: "Newton standing on the shoulders of DMRG: quadratically convergent tensor network algorithms"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37277"
summary: "arXiv:2612.37277v1 Announce Type: new Abstract: We construct a quadratically convergent algorithm for contracting two-dimensional tensor networks. At the heart of our method lies a natural fixed-point"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37277v1 Announce Type: new Abstract: We construct a quadratically convergent algorithm for contracting two-dimensional tensor networks. At the heart of our method lies a natural fixed-point condition that characterizes the optimal boundary MPS approximation to the leading eigenvector of the transfer matrix, which we solve directly with Newton's method rather than a variational optimization. Its quadratic convergence leads to a fundamental speed-up when starting from a partially converged starting point compared to other algorithms such as iDMRG, VUMPS, CTMRG and Riemannian optimization. Our variant converges the full variational wavefunction to machine precision, yielding the same precision for energies as for all other observables. The main technical tool is the construction of a preconditioner that resolves two natural scales which set the convergence of the optimization problem: the inverse correlation length, and the gap between the smallest kept Schmidt coefficient and the largest discarded one.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37277) | 2026-12-23
