---
title: "End-to-End Machine Learning Method of Optimizing Quantum Circuit using ZX-Calculus"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07437"
summary: "arXiv:2612.07437v1 Announce Type: new Abstract: Quantum circuit optimization is essential for practical implementation of quantum algorithms on physical platforms and ZX-calculus offers a flexible lan"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07437v1 Announce Type: new Abstract: Quantum circuit optimization is essential for practical implementation of quantum algorithms on physical platforms and ZX-calculus offers a flexible language for circuit simplification through rewriting the diagram sequentially. However, circuit extraction from an arbitrary diagram remains a major obstacle to applying ZX-calculus to circuit optimization. To address this bottleneck, we trained an agent called extractor to extract quantum circuits from ZX-diagrams. By integrating it into the training process of another agent (optimizer), we realize an end-to-end machine learning workflow in the sense that the whole rewriting process is controlled by models without heuristic strategies designed by human. Moreover, we introduce a tunable normalized objective that further enables policies with different priorities among T, two-qubit, and total-gate reduction. Numerical experiments show that the learned optimizer outperforms classical algorithms in PyZX library in mean two-qubit and total-gate reduction on Clifford circuits, while on Clifford+T circuits it maintains competitive T reduction while substantially improving two-qubit and total-gate reduction behavior.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07437) | 2026-12-07
