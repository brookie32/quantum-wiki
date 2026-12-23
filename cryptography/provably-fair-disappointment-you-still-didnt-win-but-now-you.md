---
title: "Provably Fair Disappointment: You Still Didn't Win, but Now You Can Verify It"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34951"
summary: "arXiv:2612.34951v1 Announce Type: cross Abstract: Every year on the 22nd of December, the Spanish Christmas Lottery gives away thousands of million of euros in prizes among the holders of 1807 winning"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34951v1 Announce Type: cross Abstract: Every year on the 22nd of December, the Spanish Christmas Lottery gives away thousands of million of euros in prizes among the holders of 1807 winning numbers. Although the ceremony is public, broadcast live and supervised by officials, no one watching it can verify a posteriori that the winning numbers were drawn uniformly at random. Worse still, no one can rule out that somebody knew some of them in advance. We analyze the complete lists of winning numbers from 2011 to 2025 and find them compatible with an ideal uniform draw. However, we argue that statistical compatibility is not evidence of fairness. A perfectly predictable draw would pass the same statistical tests. We then formalize what it means for a lottery draw to be uniform, unpredictable and publicly verifiable, and propose a protocol that meets these requirements by combining two independent sources of randomness: the public randomness beacon produced by the drand quicknet network of the League of Entropy, and fresh randomness produced on site by a quantum random number generator, committed to before the beacon round is released. Anyone who knows which commitment was shown during the live broadcast can verify the outcome of the draw from a short public transcript. The draw remains uniform and unpredictable as long as at least one of the two sources is honest, and more than two thirds of a small group of independent custodians, who prevent the operator from aborting the draw, are honest too. In particular, an adversary who fully compromises the drand network learns nothing about the winning numbers, which greatly reduces the incentive to attack, bribe or take down the randomness beacon. We conclude with a discussion of the limitations of the protocol and open problems, most notably the migration to a post-quantum randomness beacon.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34951) | 2026-12-22
