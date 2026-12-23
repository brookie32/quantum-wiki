---
title: "Dynamics and Exact Recovery in k-Local Quantum Search"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2403.03237"
summary: "arXiv:2403.03237v4 Announce Type: replace Abstract: We introduce k-local quantum search, which exploits local matching information to recover an n-bit target. Each layer applies a cost rotation follow"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2403.03237v4 Announce Type: replace Abstract: We introduce k-local quantum search, which exploits local matching information to recover an n-bit target. Each layer applies a cost rotation followed by a mixer rotation, reproducing Grover's iteration at k=n and angle pi. Although the target uniquely maximizes the matching score for every k, the dynamics change sharply with locality. For k=1,2,3, alternating the rotations at any common fixed positive angle yields a nonvanishing recovery probability within O(n) layers. For fixed kge4, a spectral barrier keeps this probability exponentially small even over exponentially many layers. At angle pi, grouping all cost rotations before all mixer rotations overcomes this barrier, restoring a positive limiting probability with O(n) rotations and unchanged cumulative angles. To study how much local information is needed for recovery, we turn to planted k-SAT with a single random list of m clauses. For fixed kge4, the exponential separation persists on typical instances with m=Theta(n^2). This quadratic scale is necessary and sufficient for nonvanishing single-run recovery with grouped rotations at any fixed k. For k=1,2,3, the same threshold holds for alternation at a fixed positive common angle within O(n) layers. Far below this threshold, at m=Cnln n for sufficiently large fixed C, the single-run hit probability on typical lists is at most e^{-Omega(n/ln n)}. Despite this suppression, both protocols preserve reliable bitwise information, enabling exact recovery by majority voting. Under a uniform target prior, this matches the information-theoretically optimal clause scale of classical literal voting. With high probability, O(ln n) independent runs on the same list yield no exact hit, yet their bitwise majority recovers the target.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2403.03237) | 2026-12-22
