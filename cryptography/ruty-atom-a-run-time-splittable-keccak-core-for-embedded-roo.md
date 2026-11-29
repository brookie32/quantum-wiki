---
title: "RUTY-ATOM: A Run-Time Splittable Keccak Core for Embedded Roots of Trust"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3086"
summary: "An embedded root of trust must serve three Keccak families: SHAKE for post-quantum standards, 12-round TurboSHAKE for speed, and the narrow MiniSHAKE, a preprint, for short messages. A Keccak register"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

An embedded root of trust must serve three Keccak families: SHAKE for post-quantum standards, 12-round TurboSHAKE for speed, and the narrow MiniSHAKE, a preprint, for short messages. A Keccak register holds one state at a time, so a narrow state leaves half of it idle. RUTY-ATOM is a round-per-clock Keccak core, or atom: one software write per job divides its 1600-bit register into one 1600-bit state or two 800-bit states. On an AUP-ZU3 board the second width costs 645 LUTs (8.7%) per atom and no clock. Under a job-graph scheduler, four atoms sign SLH-DSA-SHAKE-128f in 3.68 ms, byte-identical to FIPS 205; one authenticates 1 MiB of firmware in 1.90 ms, and two fill the 19.2 Gb/s memory port with KangarooTwelve. The split raises hash-chain throughput 1.80×, yet a signature gains 1.26× on one atom and nothing on four, where the processor dominates. Amdahl's law, with the share of time in rounds measured, predicts what halving that time gains a chain, signature and tree to within 8% and explains a prior accelerator's 2.4%; two applications were forecast before they ran.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3086) | 2026-11-27
