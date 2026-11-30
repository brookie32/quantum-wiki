---
title: "Falcon Punch: A Practical Electromagnetic Fault Attack on Falcon Signature Verification"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3095"
summary: "Falcon is one of the most compact post-quantum digital signature schemes, selected by NIST for standardization as FN-DSA. Its verification routine is simple and relies on integer-only arithmetic, allo"
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

Falcon is one of the most compact post-quantum digital signature schemes, selected by NIST for standardization as FN-DSA. Its verification routine is simple and relies on integer-only arithmetic, allowing fast and competitive performance. Some work has shown in simulation, that a single instruction skip can make a verifier accept a forged signature. In this work, we describe a new non-trivial attack path during the Falcon verification routine. We demonstrate a practical electromagnetic fault injection (EMFI) attack on an STM32F446 running the FN-DSA reference implementation from the pqm4 library. We show that, using an accessible EMFI bench setup, an adversary can get invalid signatures accepted, even without code instrumentation for triggering. We also show that the same vulnerable pattern is present in other FN-DSA implementations. Finally, we propose a simple countermeasure for the targeted implementation to prevent this attack path.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3095) | 2026-11-28
