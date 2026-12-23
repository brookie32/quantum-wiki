---
title: "Segment Lengths in Query-Optimal Exact Quantum Algorithms"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33226"
summary: "arXiv:2612.33226v1 Announce Type: new Abstract: The exact version of Deutsch's algorithm computes the parity of two bits in one query. Three calls on disjoint pairs give an optimal test for even parit"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33226v1 Announce Type: new Abstract: The exact version of Deutsch's algorithm computes the parity of two bits in one query. Three calls on disjoint pairs give an optimal test for even parity on six bits. If we also reject the two constant strings, the three pairwise XORs no longer suffice, yet the exact quantum query complexity remains three. We prove that the modified test requires exactly four queries if only classical information passes between queries. The modified test is F_3, where F_m accepts exactly the 2m-bit strings of weight mpm1 for mge2. A reset discards all quantum information and retains only a classical record. Requiring a reset between consecutive queries raises the known minimum of m queries to m+1 for mge3 and leaves it unchanged for m=2. Resets divide a run into segments. Let L be the number of queries in the longest segment. Among exact algorithms using at most m queries, the minimum worst-case value of L is m-1 for 2le mle11 and m thereafter. This holds whether each length is fixed at segment entry or chosen adaptively. In every query-optimal algorithm for F_m, each accepting path uses all m queries. We characterize the distributions of ordered segment lengths attainable by adaptive resets on uniformly random accepting inputs. For mge12, adaptivity reduces the minimum mean of L on these inputs from m to 4ln m+O(1). On the uniform Boolean cube, with early termination allowed under both rules, the minimum falls from 4m/5+O(1) to 2m/15+O(1). The ratio of the adaptive to the fixed-length minimum on the cube thus tends to 1/6.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33226) | 2026-12-22
