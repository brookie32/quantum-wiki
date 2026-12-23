---
title: "Memory requirements and learning horizons in autoregressive neural quantum states"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36616"
summary: "arXiv:2612.36616v1 Announce Type: new Abstract: When neural quantum states fail, it is usually unclear whether the network is too small to represent the target state or whether training cannot find a "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36616v1 Announce Type: new Abstract: When neural quantum states fail, it is usually unclear whether the network is too small to represent the target state or whether training cannot find a representation that exists. Here, we address both questions for autoregressive neural quantum states and show that they are governed by different mechanisms. We first show that the size of a network is bounded from below by the information it must store at a cut, which is the sum of two contributions from the amplitudes and the phases, so that a state with uniform probabilities can still require a large memory because of its phases. Explicit recurrent networks for the two-dimensional cluster state and a family of parity-constrained states show that this bound is tight. On the other hand, we show that learnability is set by how far this information must be carried through the network. A recurrent network has an empirical learning horizon, a distance in its computational graph beyond which correlations are not learned even by much wider networks, equally for phases and probabilities. On two-dimensional lattices, local correlations exceed the horizon as the lattice grows, so that plain recurrent networks fail even at widths far above the required memory. We further demonstrate that skip connections restore learnability, and a memory that scales as the lower bound then suffices to learn both examples. Our results thus distinguish failures of neural quantum states that call for a larger memory from those that call for shorter paths through the network, thereby providing guidance for the design of more efficient architectures.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36616) | 2026-12-23
