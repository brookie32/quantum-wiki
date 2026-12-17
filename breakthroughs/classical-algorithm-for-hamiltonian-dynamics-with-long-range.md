---
title: "Classical algorithm for Hamiltonian dynamics with Long-Range interactions"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26973"
summary: "arXiv:2612.26973v1 Announce Type: new Abstract: Long-range interactions are ubiquitous in quantum many-body systems, and characterizing their global properties--such as return probabilities and excita"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26973v1 Announce Type: new Abstract: Long-range interactions are ubiquitous in quantum many-body systems, and characterizing their global properties--such as return probabilities and excitation-number generating functions--provides essential insight into the underlying quantum dynamics. Yet simulating these quantities poses a fundamental challenge: long-range interactions induce dense interaction graphs that degrade the efficiency of standard locality-based methods, such as cluster expansions and Lieb-Robinson bounds. Moreover, because these global observables often decay exponentially with system size, estimating them requires relative-precision guarantees, which is substantially more demanding than achieving additive error. To probe the boundary between classical simulability and potential quantum advantage, we present the first efficient classical algorithm for global quantum mean values driven by short-time Hamiltonian dynamics with long-range interactions. The fundamental idea is to decompose the logarithm of the global expectation value into connected local dynamical contributions, and the resulting spanning-tree structure enables efficient sampling. Our classical simulation framework naturally incorporates interleaved product quantum channels and, given a uniform positive lower bound on zero-time local outcome probabilities, supports polynomial-time approximate sampling via next-bit conditional log-ratios. This broadens short-time classical relative estimation to summable long-range models and generalizes tree-based cumulant estimation from thermal states to noncommuting dynamics, with numerical benchmarks on quantum systems up to 128 qubits.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26973) | 2026-12-17
