---
title: "On the complexity of random circuit sampling under general single-qubit noise"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34989"
summary: "arXiv:2612.34989v1 Announce Type: new Abstract: How much noise is sufficient to make random circuit sampling classically tractable? It has long been known that under depolarizing noise, the output of "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34989v1 Announce Type: new Abstract: How much noise is sufficient to make random circuit sampling classically tractable? It has long been known that under depolarizing noise, the output of a sufficiently deep circuit approaches the maximally mixed state, making classical sampling trivial. This intuition breaks down for nonunital noise, which can decrease entropy and drive the output distribution far from uniform. We study circuits of n qubits and polynomial depth d with Haar-random gates and general single-qubit noise characterized by its dissipation nu and bias b. We identify two complementary regimes for efficient classical sampling. For nb^2=O(log n) and ndnuge Clog[1/(epsilonelta)], our samplers achieve total variation error at most epsilon with probability at least 1-elta over the circuit. They run in polynomial time at every depth on a 1D chain and at depth dge clog[n/(epsilonelta)] on a 2D grid and on independent uniform random perfect matchings. For fixed or inverse-polynomial epsilon and elta, once the depth reaches this threshold, the last O(log n) layers alone suffice for this accuracy on all three architectures, even when the output distribution's distance from uniform approaches one. Under complexity-theoretic assumptions, we establish a complexity transition at nu=Theta(1/(nd)) when the error and failure probability are fixed and nu=Theta(log n/(nd)) when both are inverse polynomial, matching the corresponding scales for depolarizing noise. At fixed noise strength, we obtain efficient sampling at every depth on a 1D chain for any nonunitary single-qubit channel. On a 2D grid and on arbitrary sequences of matchings, we give sufficient conditions for general single-qubit noise in terms of dissipation and the dependence of the final measurement on its input. For pure amplitude damping, decay probabilities of at least 0.929 and 0.969, respectively, suffice.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34989) | 2026-12-22
