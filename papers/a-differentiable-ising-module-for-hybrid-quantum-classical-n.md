---
title: "A Differentiable Ising Module for Hybrid Quantum-Classical Neural Networks"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17457"
summary: "arXiv:2612.17457v1 Announce Type: new Abstract: Ising machines and quantum annealers solve combinatorial optimization problems by searching for low-energy spin configurations. Recent work has shown th"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17457v1 Announce Type: new Abstract: Ising machines and quantum annealers solve combinatorial optimization problems by searching for low-energy spin configurations. Recent work has shown that Ising energy minimization can itself serve as a trainable supervised model. We turn this model into a reusable deep learning component: a differentiable Ising module. Its forward pass calls an annealing solver to compute the ground-state energy of a parametric Ising Hamiltonian; its backward pass computes the analytic gradient with respect to the couplings from the spin configuration the solver returns. The module is therefore compatible with automatic differentiation in PyTorch. On top of it we build the Ising network, a shallow architecture that combines several Ising modules through a trainable linear readout. We compare the single module against the network on nine UCI benchmarks, both in their original imbalanced form and in a balanced variant, and on XOR problems of growing dimensionality. The network matches or outperforms the single module on every benchmark: it removes the tendency to collapse onto one class under imbalance and captures interactions up to six dimensions, while remaining trainable within the standard PyTorch ecosystem. A final experiment trains both models on a D-Wave quantum processor and reproduces the simulated results on a reduced XOR task.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17457) | 2026-12-14
