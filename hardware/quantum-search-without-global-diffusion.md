---
title: "Quantum Search without Global Diffusion"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2604.15435"
summary: "arXiv:2604.15435v5 Announce Type: replace Abstract: Standard quantum search works by alternating an oracle with a global diffusion operator, both of which act on every qubit that encodes the search sp"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2604.15435v5 Announce Type: replace Abstract: Standard quantum search works by alternating an oracle with a global diffusion operator, both of which act on every qubit that encodes the search space. We show that the quadratic speedup it achieves can be preserved for search problems such as single-target unstructured search, even when the operations between any two successive oracle calls are restricted to a small subset of the search qubits. We present a recursive construction that, when the state preparation unitary and the projector onto the marked subspace factorise across a partition of the search register, acts on only one register of this partition between successive oracle calls and admits an exact solution for the algorithm's dynamics. This is enabled by a degeneracy in the principal angles between successive reflections, which collapse to at most two distinct values governed by a single recursively defined angle. Applied to single-target unstructured search, which naturally satisfies this factorisation, the approach retains the O(sqrt{N}) oracle complexity of Grover search while acting on as few as log_2(log_2 N) qubits between successive oracle calls. On an 18-qubit search problem, partitioning into three stages reduces the expected non-oracle circuit depth by as much as 50%-86% relative to Grover, depending on the gate decomposition used, requiring 6.7% additional expected oracle calls. For larger problem sizes with sufficiently large partitions, this oracle overhead rapidly diminishes, and depth reductions persist when the oracle circuit is substantially deeper than the diffusion operator. More broadly, these results show that quantum search does not need to manipulate more than a small subset of qubits between successive oracle calls to achieve its quadratic speedup.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2604.15435) | 2026-12-17
