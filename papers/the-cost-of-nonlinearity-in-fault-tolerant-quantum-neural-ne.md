---
title: "The Cost of Nonlinearity in Fault-Tolerant Quantum Neural Networks"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.14542"
summary: "arXiv:2612.14542v2 Announce Type: replace-cross Abstract: Running a neural network coherently, as the oracle of Grover search or amplitude estimation, requires every activation to be a reversible Clif"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.14542v2 Announce Type: replace-cross Abstract: Running a neural network coherently, as the oracle of Grover search or amplitude estimation, requires every activation to be a reversible Clifford+T circuit. We ask how much of the cost of coherent inference the nonlinearity takes, and answer with verified circuits. A precision-adaptive compiler chooses, for a target error, the cheapest circuit in its search space among hard activations, two dyadic piecewise-linear families (adder-free DPWL-0 and the new slope-multiplexed DPWL-SM), a table-plus-multiplier circuit and measurement-cleaned lookup tables; a symbolic simulator proves every circuit correct for all inputs and all mid-circuit measurement outcomes. At 16-bit input a sigmoid costs 19--27 Toffolis at loose tolerances and 47--113 at moderate ones, 4.5--14imes fewer than a SELECT-SWAP table. On 20 benchmark datasets with cross-validation, every smooth-activation circuit is equivalent to floating point within pm0.25 percentage points. Costed end to end, compiled activations take a median 1.5% of all Toffolis in multilayer perceptrons (3.0% once the linear layers are built with tight adders), about 1% in convolutional networks, where tables take 16--75%, 0.25% in a sigmoid-attention transformer, 3% as a full softmax, and 0.31% in a CNN trained on CIFAR-10. Against the strongest table this saves 1.18--1.28imes on the whole network. Once activations are compiled, the cost of coherent inference lies in the linear layers and in products of quantum registers, not in the nonlinearity. Building 19 networks gate by gate with an independent open builder, verified on their full test sets, shows how much of that cost can go: tight adders need 2.0imes fewer Toffolis and 26% fewer qubits than our compiler's circuits, and sharing sub-sums across the neurons of a layer, with no change to any weight, saves a further 1.34imes for 43% more qubits.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.14542) | 2026-12-17
