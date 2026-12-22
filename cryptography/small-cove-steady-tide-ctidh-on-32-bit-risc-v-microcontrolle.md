---
title: "Small Cove, Steady Tide: CTIDH on 32-bit RISC-V Microcontrollers"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3491"
summary: "Consider the problem of running CTIDH, the constant-time variant of CSIDH, on a low-power 32-bit microcontroller: the group action has to perform wide prime-field arithmetic on a core with few registe"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Consider the problem of running CTIDH, the constant-time variant of CSIDH, on a low-power 32-bit microcontroller: the group action has to perform wide prime-field arithmetic on a core with few registers, fit its working buffers into a small SRAM, and keep its running time independent of the private key. In this paper we implement all four CTIDH parameter sets on bare-metal 32-bit RISC-V microcontrollers. The largest set, CTIDH-2048, used 1,010,048 bytes of stack in our measurements with the upstream memory layout. Compacting the isogeny point table and reusing polynomial buffers reduces this peak by 5.2imes in QEMU and lets CTIDH-2048 run on the ESP32-C3. On that board we use the RSA accelerator as the field multiplier: it computes CTIDH's Montgomery products in the same representation as software, and its preload operand serves as a third field input, which eliminates about one fifth of the accelerator calls in a group action. The resulting backend reduces mean key-generation time by a factor of 3.38–5.42 over generated RV32 assembly across the four sets. At 160 MHz, mean key generation takes 5.0 s for CTIDH-511 and 47.1 s for CTIDH-2048, with maxima of 5.25 s and 49.3 s in our runs, and single group actions vary with a coefficient of variation of 2.1–3.9%. For CTIDH-2048, shared-secret derivation including public-key validation takes 55.1 s. We examine secret-dependent control flow and memory accesses with host-side TIMECOP tests and RV32 binary inspection. On the board, with about 10^6 timed calls in each of seven operand classes per operation, the cycle count of each accelerator operation varies by at most one cycle, and the class means agree to within 0.0011 cycles (simultaneous 95% confidence intervals). This is empirical evidence under a timing-only threat model. Fault injection and physical side channels are out of scope.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3491) | 2026-12-20
