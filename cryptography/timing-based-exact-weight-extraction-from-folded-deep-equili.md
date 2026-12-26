---
title: "Timing-Based Exact Weight Extraction from Folded Deep Equilibrium Networks"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3606"
summary: "A folded deep equilibrium network (DEQ) reuses a single hardware layer iteratively until the change between consecutive states, the residual, drops below a stopping threshold. Early exit saves time an"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

A folded deep equilibrium network (DEQ) reuses a single hardware layer iteratively until the change between consecutive states, the residual, drops below a stopping threshold. Early exit saves time and energy on easy inputs, but it makes execution latency a direct function of the secret weights. We present a practical method to recover all parameters of the recurrent core (W, U, b) of a fixed-point folded DEQ deployed on an FPGA using execution timing alone, up to a permutation of the hidden state coordinates, without reading model outputs or internal registers. A single timed status read acts as a noiseless 1-bit decision oracle (zero errors in 8 million board tests). When the attacker can set the stopping threshold, binary search recovers exact early residuals and extracts all 528 core parameters bit-exactly on the board in 87 seconds (with fitting scaling to state dimension 24 in software and stalling at 32). When the threshold stays locked at the operator setting, bisection locates count-change boundaries that still determine every weight, recovering all 528 parameters bit-exactly on the board in 25 to 43 minutes across three weight sets (and 9 of 11 sets in software). Hardware defenses intended to keep early exit while hiding timing, namely random dummy iterations, timing jitter, and count rounding, raise query cost but fail to prevent extraction. Running a constant number of iterations is the trivial fix that closes the channel completely, at the cost of abandoning dynamic-compute savings. These results establish an empirical threat baseline showing that securing early-exit DEQs without forfeiting adaptive iteration remains an open hardware-security problem.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3606) | 2026-12-24
