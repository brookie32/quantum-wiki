---
title: "Parallelizing cascades of multicontrolled single qubit unitaries; implications for 2D cascades"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.27007"
summary: "arXiv:2612.27007v1 Announce Type: new Abstract: This paper shows that an n-qubit circuit which is a cascade (a staircase) of m multicontrolled single qubit gates can be highly parallelized. To wit: th"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.27007v1 Announce Type: new Abstract: This paper shows that an n-qubit circuit which is a cascade (a staircase) of m multicontrolled single qubit gates can be highly parallelized. To wit: there is an equivalent circuit consisting of multicontrolled single qubit gates with depth O(log m) and no ancilla; and an equivalent circuit formed from arbitrary one- and two-qubit gates with depth O(log(n-m+1)log m) and fewer than n-m ancilla. These results generalize prior work (arXiv:2510.04411) which proved depth O(log n) with no ancilla for singly-controlled one-qubit cascades. They are also more explicit than that work, giving formulas for each gate in the parallelization in terms of the controlled unitaries in the original cascade. While the above treats cascades whose wires are indexed by the interval (1, 2, ..., n), namely, a 1D grid, this paper also applies the above result to a 2D cascade, one whose wires are indexed by an n imes c grid. We parallelize 2D cascades to depth O(n log c) by a circuit of multicontrolled single qubit gates with no ancilla. This is effective for 2D cascades which are short and wide (c o infty).

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.27007) | 2026-12-17
