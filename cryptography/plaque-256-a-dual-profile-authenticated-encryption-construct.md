---
title: "PLAQUE-256: A Dual-Profile Authenticated Encryption Construction for Resource-Constrained Microcontrollers"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3621"
summary: "PLAQUE-256 v0.4.0 is an experimental permutation-based AEAD construction with a 256-bit key, 96-bit nonce and 256-bit authentication tag, specified in two packet profiles: normal (8 permutation rounds"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

PLAQUE-256 v0.4.0 is an experimental permutation-based AEAD construction with a 256-bit key, 96-bit nonce and 256-bit authentication tag, specified in two packet profiles: normal (8 permutation rounds) and extra_safe (12 rounds). Relative to v0.3.0, v0.4.0 changes only the row update of the 512-bit permutation and the domain literals. Author-run red-team and audit tests of v0.3.0 found four structural observations: a two-round tag and keystream peel, a four-round initialization distinguisher with probability one, six-round impossible differentials in a word model, and probability-one GF(2) difference relations at four rounds. Among seven candidate rows, the selected row V04_Y2 adds a data-dependent rotation of d0 + c0 to the a-update and replaces c1 = c0 XOR b1 by c1 = c0 + REV32(b1) + a1. Under the stated author-run criteria it passes all four red-team tests, a three-round strict-avalanche test and a four-round differential-linear test; the v0.3.0 row fails three of the red-team tests and the strict-avalanche test, and the rejected candidate V04_Y1 fails the strict-avalanche and differential-linear tests. A full overnight battery at N = 2 * 10^9 (r = 4..8) and 16 GiB PractRand at R = 4 and R = 5 show no departure from the null at the tested sizes. The new row costs cycles: on one 125 MHz RP2040, warm-XIP open_private at 8 bytes takes 6,347 cycles for the smaller image (3,884 bytes; +13.5% vs. v0.3.0) and 5,170 for the larger image (6,404 bytes; +27.1%). At 1,024 bytes the larger 8-round image reaches 2.44 MB/s with an exclusive destination and 1.25 MB/s with verify-first opening. RV32 back ends for three ISA levels are now built and pass all 2,178 known-answer vectors under emulation. These author-run tests do not establish a security level.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3621) | 2026-12-24
