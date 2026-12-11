---
title: "Practical Streaming Decoding of Surface Codes on a Single CPU"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16049"
summary: "arXiv:2612.16049v1 Announce Type: new Abstract: When a gate depends on a logical measurement, the controller must wait for the decoded outcome. We study this delay for two streaming decoders built on "
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16049v1 Announce Type: new Abstract: When a gate depends on a logical measurement, the controller must wait for the decoded outcome. We study this delay for two streaming decoders built on the Beyond Blossom matching engine. Exact fusion can revise earlier matches to recover a global minimum-weight correction. A sliding window commits corrections after one block of lookahead. On a single CPU, we decode X- and Z-check syndromes from rotated surface-code X-memory circuits at distances 13, 15 and 17. At a circuit noise rate of p = 0.1%, both decoders averaged less than 1 mus per round on one core at all three distances, fast enough to keep pace with a 1 MHz syndrome stream. With two decoder cores at distance 15, the mean delay from the scheduled final round to result delivery was below 8 mus for both methods. Across 100 million 10,000-round trajectories at p = 0.1% circuit noise, both decoders and a full-graph reference using the same engine agreed on every logical bit and matching weight.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16049) | 2026-12-11
