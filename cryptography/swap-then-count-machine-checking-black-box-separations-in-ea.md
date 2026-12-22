---
title: "Swap, Then Count: Machine-Checking Black-Box Separations in EasyCrypt"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3548"
summary: "We prove black-box separations in EasyCrypt with one technique, swap-then-count. To our knowledge, these are the first machine-checked black-box separations. Such separations are proved relative to a "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We prove black-box separations in EasyCrypt with one technique, swap-then-count. To our knowledge, these are the first machine-checked black-box separations. Such separations are proved relative to a collision finder, an oracle that searches the whole table for collisions of hash circuits that the adversary chooses adaptively. For one-way permutations, the proof must bound what the finder's answers reveal about a hidden point, which adaptive queries make non-trivial to capture formally. We swap the table entries at the hidden point and an independent uniform point, and run the adversary on both tables with the same coins. The runs agree until either point is queried, and by symmetry it suffices to bound the probability that the independent point is queried first. Each finder then needs two facts about one call, which EasyCrypt turns into a relational and an expectation invariant. For Simon's separation of collision resistance from one-way permutations, we bound inversion by (1+2q+6q^2)/N for N points and equal query budgets q. At q=N^{1/6}, this improves the best published bound from O(N^{-1/6}) to O(N^{-2/3}), and when the bound is below 1 and circuits have at least two inputs, an explicit attack achieves at least a quarter of it. We also give concrete bounds for the multi-collision and distributional variants. We prove Hsiao and Reyzin's separation of public-coin from secret-coin collision resistance for a finder that answers forbidden hash queries with the all-zero string. While formalising their finder, we found that its refusals can reveal the secret coins bit by bit, and EasyCrypt checks this attack. We machine-check all four separations at one input length for given budgets and derive their asymptotic forms on paper.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3548) | 2026-12-22
