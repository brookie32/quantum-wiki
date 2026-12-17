---
title: "Constrained Quantum Optimization at Utility Scale: Application to the Knapsack Problem"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2603.00260"
summary: "arXiv:2603.00260v2 Announce Type: replace Abstract: Constrained combinatorial optimization problems are challenging for quantum computing, particularly at utility scale on near-term hardware. At the s"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2603.00260v2 Announce Type: replace Abstract: Constrained combinatorial optimization problems are challenging for quantum computing, particularly at utility scale on near-term hardware. At the same time, these problems are of practical significance in industry. One example is the unit commitment (UC) problem in energy systems, which involves both discrete and continuous decision variables. We show how a simplified single-period UC formulation can be reduced to a family of one-dimensional knapsack problems parameterized by a single marginal-cost variable. We investigate copula-QAOA (cop-QAOA) for the knapsack problem, which biases the quantum state toward feasible configurations through a warm-start distribution and constant-depth mixers. We benchmark cop-QAOA in simulation and on IBM Quantum hardware with up to 150 qubits, including instances for which Gurobi struggles to certify optimality. Our results show that, with only a few QAOA rounds, cop-QAOA improves upon the lazy-greedy warm-start baseline and, when combined with classical post-processing, yields solutions matching or closely approaching those obtained by Gurobi and the dedicated knapsack solver COMBO. To the best of our knowledge, this work presents the largest experimental demonstration of the one-dimensional knapsack problem on IBM Quantum hardware to date.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2603.00260) | 2026-12-17
