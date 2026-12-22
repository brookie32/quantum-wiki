---
title: "EolveMul-0: High-Speed Cryptographic Arithmetic across Arm Microarchitectures, An Engineering Report"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3539"
summary: "EvolveMul-0 provides AArch64 and Thumb-2 routines for integer and finite-field arithmetic. A large language model rewrites symbolic assembly. SLOTHY handles register allocation and optional scheduling"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

EvolveMul-0 provides AArch64 and Thumb-2 routines for integer and finite-field arithmetic. A large language model rewrites symbolic assembly. SLOTHY handles register allocation and optional scheduling. Timings on each core guide the search. On the Cortex-A76, speedups over the fastest library measured at each of 17 integer widths from 256 to 1,048,576 bits range from 1.48× to 4.80×. Our multipliers also led at all 14 widths tested on both Apple M4 core types and all ten on the Cortex-M4 and Cortex-M55. Our field routines cover 16 primes and extensions up to degree twelve. Replacing two routines saves up to 68.35% of SQIsign verification cycles. MIKE key exchange speeds up by 1.83–2.28× across six parameter sets.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3539) | 2026-12-22
