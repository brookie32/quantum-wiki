---
title: "The One and the Many: Polynomial-Time Shadow Tomography"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.32995"
summary: "arXiv:2612.32995v1 Announce Type: new Abstract: Shadow tomography asks us to estimate the means of M given observables on an unknown n-qubit state. Our polynomial-time algorithms estimate all M observ"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32995v1 Announce Type: new Abstract: Shadow tomography asks us to estimate the means of M given observables on an unknown n-qubit state. Our polynomial-time algorithms estimate all M observable means to additive error arepsilon with probability at least 2/3. For arbitrary Pauli lists we use O(arepsilon^{-4}log^2 M) samples, at most two copies at a time, and 2n qubits including workspace. For general observables given by circuits we improve the polynomial-time sample bound from O(arepsilon^{-2}sqrt M) to O(arepsilon^{-2}log^5 M) in batches of O(arepsilon^{-2}log^4 M). At fixed accuracy and polylogarithmic sample complexity, our worst-case batch sizes are optimal for Paulis and optimal up to logarithmic factors in general. Both algorithms exploit the uncertainty principle. The incompatibility that obstructs simultaneous measurement also constrains how the observable means can move. Our measurement is gentle in one direction. As we weakly measure the list, we protect the expectation of a single squared loss chosen by online learning from earlier readings. This limits the average squared drift across the list. To catch individual errors the average can still hide, we use Bell comparisons for Paulis and threshold tests for general observables. We apply both algorithms to gradient estimation in ADAPT-VQE.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.32995) | 2026-12-22
