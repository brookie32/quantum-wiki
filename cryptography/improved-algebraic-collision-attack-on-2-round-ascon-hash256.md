---
title: "Improved Algebraic Collision Attack on 2-Round Ascon-Hash256"
date: "2026-12-31"
updated: "2027-01-02"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3723"
summary: "Ascon-Hash256 is the 256-bit sponge hash function standardized in NIST SP 800-232. For 2-round Ascon-Hash256, no practical collision had previously been found, while recent exhaustive SAT search estab"
last_verified: "2027-01-02"
review_by: "2027-04-02"
stale: false
---

Ascon-Hash256 is the 256-bit sponge hash function standardized in NIST SP 800-232. For 2-round Ascon-Hash256, no practical collision had previously been found, while recent exhaustive SAT search established that no capacity-erasing differential trail has weight below 156 and gave a theoretical collision attack with claimed complexity 2^61.79 calls to the 2-round permutation f^2. Since trail weight 156 is minimal, further progress relies on exploiting the algebraic structure of the round function. By expressing the differential block's Round-0 inputs via the linear condition z = s_3 ⊕ s_4, all five Round-0 S-box outputs become jointly affine in the differential message block and s_3. This representation enables direct computation of conditional collision probabilities, exposes severe rank deficiency and solution clustering inherent to the weight-156 trail that shift prior full-rank complexity estimates upward by roughly 10.9 bits, and yields deterministic and probabilistic backward reductions into the preceding message block. Combining these reductions with a 6-block prefix-linearized framework and bit-sliced quadratic solving lowers the theoretical complexity to 2^56.65 calls to f^2 with negligible memory. Deploying a GPU-adapted implementation, we obtain the first practical collision on 2-round Ascon-Hash256, consisting of two 48-byte messages that reach an identical 320-bit internal state.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3723) | 2026-12-31
