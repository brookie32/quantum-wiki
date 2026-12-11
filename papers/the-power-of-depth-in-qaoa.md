---
title: "The Power of Depth in QAOA"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17208"
summary: "arXiv:2612.17208v1 Announce Type: new Abstract: We establish a query-complexity hierarchy for the quantum approximate optimization algorithm (QAOA). For every fixed pgeq1, we construct a classically h"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17208v1 Announce Type: new Abstract: We establish a query-complexity hierarchy for the quantum approximate optimization algorithm (QAOA). For every fixed pgeq1, we construct a classically hard ensemble of oracle objectives C on N-bit strings. Starting from the uniform superposition, a p-layer QAOA circuit with the standard transverse-field mixer and fixed, instance-independent angles finds an optimal solution on every instance in polynomial time with probability 1-2^{-Omega(N)}. Under quantum evaluation access by coherent modular addition, every quantum algorithm fixed independently of the sampled instance and making fewer than p total queries has success probability at most 2^{-Omega(N)} on average over the ensemble. The same bound holds for randomized adaptive classical algorithms making 2^{o(N)} evaluation queries. To our knowledge, this is the first constant-versus-exponential quantum-classical oracle-query separation for optimization using standard constant-depth QAOA. We further construct a single fixed oracle for which, at every fixed depth p, a p-layer QAOA solves a search problem outside the (p-1)-query level of bounded-error quantum polynomial-time search (mathsf{FBQP}). This yields strict total evaluation-query hierarchies for QAOA and mathsf{FBQP}. Additionally, we show that (p-1)-layer QAOA still fails to solve the p-th oracle problem even when provided angles that are optimized separately for each sampled objective, further solidifying the power of depth in QAOA.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17208) | 2026-12-11
