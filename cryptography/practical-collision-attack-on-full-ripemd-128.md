---
title: "Practical Collision Attack on Full RIPEMD-128"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3700"
summary: "We presented a practical collision attack on full 64-step RIPEMD-128 under the standard initial value, extending previous verifiable standard-IV collisions from 54 steps to the complete hash function."
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

We presented a practical collision attack on full 64-step RIPEMD-128 under the standard initial value, extending previous verifiable standard-IV collisions from 54 steps to the complete hash function. Our multi-block framework combines a distinguished-point birthday search for a near-collision in Block~1 with SAT-solver-based modular differential characteristics and message modification in subsequent blocks. By fixing only a few bits of selected message words in advance, we substantially increase the probability that uncontrolled conditions in rounds 2 and 3 hold, bringing the single-block step-fraction cost to 2^{55.2} - 2^{56.42} evaluations. Under our multi-block model, a Markov transition trade-off achieves an estimated time complexity of 2^{60.55} compression function evaluations, and we exhibited a verified three-block colliding pair found in practice. Because Block 1 treats the compression function as a black box, our framework transfers directly to fixed-prefix collisions at the same complexity and extends to equal-length, block-aligned chosen-prefix collisions up to a small constant factor. Interesting directions for future work include further lowering the single-block complexity of subsequent blocks, exploring wider sets of cancellable chaining value differences to reduce the Block 1 cost, and investigating whether fixed message-word bit conditions can improve collision attacks on other ARX hash functions such as RIPEMD-160.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3700) | 2026-12-30
