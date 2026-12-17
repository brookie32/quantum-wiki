---
title: "Early measurement and truncation of QAOA light cones: exact rules and worst-case error bounds"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26572"
summary: "arXiv:2612.26572v1 Announce Type: new Abstract: In the quantum approximate optimization algorithm (QAOA) for Max-Cut, the probability that an edge is cut depends only on its light cone, the nodes with"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26572v1 Announce Type: new Abstract: In the quantum approximate optimization algorithm (QAOA) for Max-Cut, the probability that an edge is cut depends only on its light cone, the nodes within distance p, where p is the depth. We study the error made when nodes of the light cone are replaced by classical bits too early. Our main results are worst-case error bounds with explicit constants for two such rules, for nodes at any distance and for weighted graphs. The first rule replaces a node by a classical Markov chain and is a form of Pauli-path truncation; the second deletes the later links of the node. The bounds show a simple mechanism: at fixed angles, every neighbour in the outer shell that has no other link into the light cone records the bit of the node and multiplies the Markov error by |osgamma_1|, where gamma_1 is the first cost angle. Explicit examples on three and four nodes attain both bounds at p=2. The exact rule behind the truncation is known: a node at distance r can be measured right after mixer layer p-r. At p=2 the register then depends on how the neighbours of the edge are linked to each other, not on their degrees, and our schedule needs at most 7 qubits per edge on four of five test graphs and 21 on the fifth. At p=3 it needs far more on a graph with hubs. The bounds are often loose, rarely certify a useful truncation, and should not be used to choose between the two rules. All theorems, propositions and corollaries are formally verified in the proof assistant Lean.



## Related
- [[on-the-role-of-problem-structure-in-single-layer-qaoa|On the Role of Problem Structure in Single-Layer QAOA]]
- [[fault-tolerant-cost-of-shallow-qaoa-on-near-symmetric-optimi|Fault-tolerant cost of shallow QAOA on near-symmetric optimization problems]]
- [[promise-of-graph-sparsification-and-decomposition-for-noise-|Promise of Graph Sparsification and Decomposition for Noise Reduction in QAOA: Analysis for Trapped-Ion Compilations]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26572) | 2026-12-17
