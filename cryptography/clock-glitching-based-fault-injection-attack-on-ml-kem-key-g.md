---
title: "Clock Glitching based Fault Injection Attack on ML-KEM Key Generation"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3527"
summary: "ML-KEM is a cryptographic scheme that can be used to establish a shared secret key over insecure channels. Although designed to resist classical and quantum cryptanalysis, its implementations remain v"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

ML-KEM is a cryptographic scheme that can be used to establish a shared secret key over insecure channels. Although designed to resist classical and quantum cryptanalysis, its implementations remain vulnerable to physical attacks. We present a practical clock-glitch fault-injection attack against the key-generation routine on an STM32F303 microcontroller using ChipWhisperer-Lite. By skipping a single instruction that invokes error vector addition, the attack transforms the public-key relation to the error-free relation mathbf{t}'=mathbf{A}mathbf{s}. This enables complete recovery of the secret vector via Gaussian elimination. Across 2,041 trials, we achieve full recovery in 4.07% of attempts, with the vulnerable timing region located at approximately 82.3% of key-generation execution. The attack requires no spatial localisation on silicon hardware to trigger faults while using only one successful fault per recovery.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3527) | 2026-12-22
