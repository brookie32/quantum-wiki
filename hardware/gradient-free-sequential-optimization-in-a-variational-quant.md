---
title: "Gradient-free sequential optimization in a variational quantum algorithm for solving the Poisson equation"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.32089"
summary: "arXiv:2612.32089v1 Announce Type: new Abstract: Variational quantum algorithms (VQAs) have been proposed as a promising approach for solving partial differential equations on quantum computers, includ"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32089v1 Announce Type: new Abstract: Variational quantum algorithms (VQAs) have been proposed as a promising approach for solving partial differential equations on quantum computers, including the Poisson equation based on a variational energy formulation. In practice, however, their performance depends strongly on the classical optimization procedure, especially under finite-shot sampling. In this work, we study gradient-free optimization for a VQA solving the Poisson equation, focusing on a sequential optimization method that takes advantage of the trigonometric structure of the cost function with respect to individual circuit parameters. For the Poisson cost considered here, the one-parameter cost profile is a ratio of sinusoidal linear forms and can therefore be reconstructed from five cost-function evaluations. We compare this optimizer with BFGS, supplied with analytic gradients, and COBYLA in simulations of a hardware-efficient ansatz (HEA) under ideal and finite-shot sampling conditions. With only 1000 shots per measurement, all runs of the sequential optimizer reach a fidelity above 0.99, whereas none of the BFGS or COBYLA runs do, and the sequential optimizer requires fewer cost-function evaluations than BFGS. It also scales better than BFGS: with 1000 shots, it maintains median fidelities of at least 0.98 for up to 6 qubits with 2-8 layers, whereas BFGS fails in all runs for the 4-6-qubit circuits tested, even with a rescaled cost. We show that BFGS fails under sampling because the decrease of the cost in its line search is smaller than the shot noise, even though the gradient itself is estimated accurately.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.32089) | 2026-12-22
