---
title: "Joint Optimization of Shallow Clifford Measurements for Molecular Energy Estimation"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17178"
summary: "arXiv:2612.17178v1 Announce Type: new Abstract: Estimating molecular energies on quantum computers requires coordinating circuit selection with shot allocation. From a state-independent confidence bou"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17178v1 Announce Type: new Abstract: Estimating molecular energies on quantum computers requires coordinating circuit selection with shot allocation. From a state-independent confidence bound, we derive marginal gains that guide both tasks and concentrate shots on a compact circuit library. Optimal continuous shot fractions are independent of the total budget and can be rounded once to construct a repeatable batch. At depth two and beyond, sequential gate fixing can obscure interlayer dependencies induced by overlapping light cones and favor identity gates in the deepest two-qubit layer. We instead optimize a smooth product ensemble of Clifford circuits jointly across layers using exact tensor-network gradients. Conditional projection then yields a deterministic circuit without decreasing the expected score. Across seven molecules with 8--20 qubits, our method reduces the estimated shot count for chemical accuracy relative to product-basis ShadowGrouping by a median of 55% at depth two and 64% at depth three (up to a factor of 8.1), while cutting the number of distinct circuits on HCl by over two orders of magnitude.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17178) | 2026-12-11
