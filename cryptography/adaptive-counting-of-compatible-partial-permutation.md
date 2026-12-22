---
title: "Adaptive Counting of Compatible Partial Permutation"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3509"
summary: "We determine the optimal classical PRF advantage, up to constant factors, for five constructions that make two permutation calls and use one XOR. The underlying permutations are secret and uniformly r"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We determine the optimal classical PRF advantage, up to constant factors, for five constructions that make two permutation calls and use one XOR. The underlying permutations are secret and uniformly random on (N=2^n) points. We count partial permutations compatible with an adaptive query transcript and weight each by its number of completions. For mathtt{SUMPIP}, mathtt{sEDM}, and mathtt{sEDMD}, we compare coefficients of generating functions that count compatible paths or trees. For Encrypted Davies-Meyer (mathtt{EDM}) and one-block mathtt{LXoP}, we isolate the contribution of output collisions to the transcript likelihood. With (qge2) queries to the construction alone, the optimal advantage is (Theta(q/N)) for the first three constructions and (Theta(min{q^2/N^2,q/N^{3/2}})) for the other two. These bounds hold throughout each input domain, including (q=N/2) for mathtt{LXoP}.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3509) | 2026-12-21
