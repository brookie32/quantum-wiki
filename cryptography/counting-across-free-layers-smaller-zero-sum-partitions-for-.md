---
title: "Counting Across Free Layers: Smaller Zero-Sum Partitions for Keccak-f, Ascon-p, Xoodoo and Gaston"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3493"
summary: "Zero-sum partitions split the state space of a permutation into cells, fixed in advance, whose inputs and outputs both sum to zero. They are structural distinguishers that reach all 24 rounds of Kecca"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Zero-sum partitions split the state space of a permutation into cells, fixed in advance, whose inputs and outputs both sum to zero. They are structural distinguishers that reach all 24 rounds of Keccak-f[1600]. The Keccak designers nevertheless retained 24 rounds for two main reasons. First, to use a partition, an attacker must query a whole cell, but the security claim of a sponge with capacity c only covers attackers with at most 2^{c/2}le2^{800} queries. Second, in a sponge the inner part of the state cannot be chosen directly. The first reason applies only while the cells have more than 2^{c/2} elements, so the cell size at a given number of rounds shows how far this reason alone protects the permutation. We make the cells smaller with two degree counts. First, between two free S-box layers, each side also credits the other dimensions of the cell, as Todo's division-property rule allows. We give a closed-form expression for this count. To our knowledge, counting the other dimensions together with the full S-boxes on the backward side is new. Second, in the round after a free hi layer, which we call the weighted round, the linear forms admit weights 0, 1/2 and 1, and matroid intersection gives the best weights with sum at most 1 on each multiplied pair. For 17 of the 24 rounds of Keccak-f[1600] we obtain zero-sum partitions with cells of 2^{730}, below the designers' threshold 2^{800}. To our knowledge, no previously published 17-round distinguisher of Keccak-f[1600] has data complexity below this threshold. The best published partition has cells of 2^{1370}, and known methods give 2^{779} in our search. The 2^{730} cell is the smallest within our weighted-round construction under the degree bounds used here. Under the same bounds, the analysed two-free-layer construction without the weighted round requires at least 2^{731} elements. The counts also give smaller partitions of Keccak-f[1600] and Keccak-f[800] at other round counts, a full-round partition of Gaston with cells of 2^{104} and a 16-round partition of Xoodoo with cells of 2^{160}, below the 2^{106} and 2^{164} of known methods in our constructions. We construct a full-round single set of 2^{48} for Ascon-p and new linear structures of Xoodoo and Gaston.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3493) | 2026-12-20
