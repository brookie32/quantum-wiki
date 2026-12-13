---
title: "Joint Guess-and-Determine Rebound Attack"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3332"
summary: "We present improved classical collision attacks on two representative Hirose double-block-length hash functions, Romulus-H and HCF-AES-256, within a unified joint guess-and-determine rebound framework"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We present improved classical collision attacks on two representative Hirose double-block-length hash functions, Romulus-H and HCF-AES-256, within a unified joint guess-and-determine rebound framework. By combining algebraic and meet-in-the-middle inbound solving with differential outbound propagation across two key-sharing branches, we significantly extend the best known reduced-round attacks on both primitives. For Romulus-H, we obtain practical collisions on 11 and 12 rounds and theoretical collision attacks on 13, 14, and 15 rounds with estimated time complexities of 2^{66.83}, 2^{109.25}, and 2^{118.87} compression calls, respectively. We further provide concrete semi-free-start collision instances on 13, 14, and 15 rounds, following the exact differential characteristics used in our theoretical attacks. For HCF-AES-256, we present free-start collision attacks on 10 and 11 rounds with estimated time complexities of 2^{62} and 2^{108} for constants with all bytes nonzero and for a fixed single-byte constant, respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3332) | 2026-12-12
