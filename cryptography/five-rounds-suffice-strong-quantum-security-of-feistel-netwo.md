---
title: "Five Rounds Suffice: Strong Quantum Security of Feistel Networks"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3524"
summary: "Luby and Rackoff (SICOMP '88) proved that four rounds of a Feistel network give a strong pseudorandom permutation (SPRP) in the classical setting. In the quantum setting, with superposition access to "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Luby and Rackoff (SICOMP '88) proved that four rounds of a Feistel network give a strong pseudorandom permutation (SPRP) in the classical setting. In the quantum setting, with superposition access to the permutation and its inverse, Ito et al. (CT-RSA '19) showed that four rounds are insecure, while Carolan (STOC '26) proved that seven rounds suffice. These results left open whether five rounds suffice. In this paper, we prove that five rounds suffice, settling the minimum number of rounds for strong quantum pseudorandomness. For balanced five-round Feistel on 2n bits with independent uniform round functions, the distinguishing advantage is at most min{1,16q^2/2^{n/2}} for q adaptive quantum queries in both directions. Our starting point is Carolan's compressed-oracle framework, which does not extend directly from seven rounds to five. With a single outer round on each side, a pairwise condition used in his analysis fails, and an entry in the middle compressed table may admit several local matches. We handle the former by a spectral bound on the outer functions and the latter by proving uniqueness of the global matching on a forest. The proof extends in two directions. First, both outer functions can be derived from a single n-bit key, shared by all tweaks in the tweakable setting, while retaining an O(q^2/2^{n/2}) advantage bound. Second, for unbalanced Feistel with five independent uniform round functions, splitting the 2n-bit block in the ratio 4:3 up to rounding and updating the longer branch in odd rounds improves our query lower bound for constant advantage from Omega(2^{n/4}) to Omega(2^{2n/7}).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3524) | 2026-12-22
