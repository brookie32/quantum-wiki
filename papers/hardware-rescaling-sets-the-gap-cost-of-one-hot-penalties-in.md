---
title: "Hardware Rescaling Sets the Gap Cost of One-Hot Penalties in Quantum Annealing"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33563"
summary: "arXiv:2612.33563v1 Announce Type: new Abstract: Constrained problems are usually sent to quantum annealers as quadratic unconstrained binary optimization (QUBO) problems, with the constraints added as"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33563v1 Announce Type: new Abstract: Constrained problems are usually sent to quantum annealers as quadratic unconstrained binary optimization (QUBO) problems, with the constraints added as a penalty. A driver that commutes with the constraint, such as an XY driver for one-hot groups, removes the penalty and has often been found to give a larger minimum gap. We ask where this difference comes from. For transverse-field annealing with a one-hot penalty of weight A, we prove that after rescaling to a fixed hardware range the minimum gap is at most 4elta_C/(2A-w), where elta_C is the cost gap between the two best feasible solutions and w the largest within-group cost coupling. Without rescaling the bound does not depend on A. Exact diagonalization of random one-hot assignment problems, with the penalty weight tuned per instance, agrees. Under D-Wave-style rescaling the XY gap is a median 2.28 times larger, against 1.25 without rescaling, and the XY driver reaches 90% success 2.9 times sooner, against 1.3. Most of the gap lost to the penalty is thus lost to the dynamic range it occupies.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33563) | 2026-12-22
