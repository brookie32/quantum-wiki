---
title: "Compact SQIsign Verification for Post-Quantum Firmware Updates on Arm Cortex-M33 and Cortex-M4 Microcontrollers"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3610"
summary: "Firmware updates in IoT networks are typically authenticated with RSA or ECC signatures, which a sufficiently capable quantum computer running Shor's algorithm can break. We present compact post-quant"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Firmware updates in IoT networks are typically authenticated with RSA or ECC signatures, which a sufficiently capable quantum computer running Shor's algorithm can break. We present compact post-quantum digital signature verifier implementations for IoT firmware updates based on SQIsign 3.0 (NIST level I, 83-byte public key, 200-byte signature), allowing low-cost microcontrollers to verify updates while remaining fully compatible with the reference signer. Targeting tight flash and RAM budgets such as custom bootloaders, we design three verification profiles with distinct speed-versus-memory trade-offs: Compact and Mini (each in portable C and C+ASM variants), and an assembly-only Micro profile. Across these profiles, we shrink code size and working memory through byte-coded formula interpreters, tailored field arithmetic, buffer reuse, and targeted compiler selection between GCC and Clang. Evaluated on Cortex-M33 and Cortex-M4 microcontrollers against compiler-tuned reference builds, our verifiers use up to 88% less flash and 90% less stack than the corresponding reference implementations on the Cortex-M33. On that core, the smallest profile requires about 2.9 KiB of flash for the verifier code, the most RAM-efficient build uses about 3.3 KiB of stack, and the fastest verifies in 89.1 Mcycles (0.59 s at 150 MHz). On the Cortex-M4 at 100 MHz, the fastest build verifies in 1.23 s. These results make practical post-quantum firmware authentication feasible even on extremely low-cost, heavily constrained microcontrollers.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3610) | 2026-12-24
