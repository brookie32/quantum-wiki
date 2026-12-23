---
title: "Sequence Dependence in the Partial Distillation of Graph States"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35645"
summary: "arXiv:2612.35645v1 Announce Type: new Abstract: Conventional graph state purification consumes multiple copies of the target. For large graphs, even a second copy can be difficult to prepare and distr"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35645v1 Announce Type: new Abstract: Conventional graph state purification consumes multiple copies of the target. For large graphs, even a second copy can be difficult to prepare and distribute with sufficient fidelity. We use the term partial distillation for protocols that purify a single target with auxiliary states on small subgraphs. An auxiliary state on a vertex and its neighbors lets us check that vertex's stabilizer generator. Although the generators commute, reordering the checks can turn a fidelity loss into a gain. Even ideal circuits can transfer auxiliary-state errors after the last opportunity to detect them. Checking n generators once each gives n! sequences. Greedily maximizing immediate fidelity avoids exhaustive search but can eliminate every purifying sequence. Fidelity alone cannot reveal which errors remain detectable. To guide sequence selection, we develop PairMoment, a reduced model that uses pairwise stabilizer correlations to predict how postselection changes error probabilities. It reduces storage per candidate state from 2^n graph-basis coefficients to O(n^2) moments. Exhaustive comparisons confirm that PairMoment achieves near-optimal output fidelity across graph topologies and noise levels. In our resource comparison, PairMoment yields higher mean fidelity than random selection while using fewer auxiliary qubits per accepted output on average. On larger graphs, our sequences raise the target fidelity even when every randomly sampled sequence lowers it. Check order thus provides an additional degree of freedom in protocol design.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35645) | 2026-12-23
