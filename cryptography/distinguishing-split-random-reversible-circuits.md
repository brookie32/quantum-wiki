---
title: "Distinguishing Split Random Reversible Circuits"
date: "2026-11-29"
updated: "2026-12-02"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3120"
summary: "Canetti, Chamon, Mucciolo, and Ruckenstein [TCC 2024] propose a new framework for obfuscating reversible circuits through local mixing. This framework has sparked significant interest, and variants ha"
last_verified: "2026-12-02"
review_by: "2027-03-02"
stale: false
---

Canetti, Chamon, Mucciolo, and Ruckenstein [TCC 2024] propose a new framework for obfuscating reversible circuits through local mixing. This framework has sparked significant interest, and variants have even been implemented and experimentally studied. If this framework remains secure, it will have tremendous utility in cryptography, as it could transfer many applications of obfuscation - which are currently confined to theoretical study - into practical solutions. Unfortunately, we demonstrate that a key step in the current security justification for their framework is invalid. In particular, Canetti et al. reduce the task of obfuscating general reversible circuits to the task of obfuscating random circuits. This step is rigorous but conditioned on a new yet natural Split Circuit Pseudorandomness (SCP) assumption. Existing cryptanalytic effort has focused instead on the underlying obfuscation proposal for random circuits. We show, however, that the SCP assumption is false through a simple attack; strikingly, our attack only looks at the first gate of the circuit, ignoring the rest of the circuit entirely. Our attack is also very general, and applies to a wide range of variations of the original SCP assumption. Our attack does not directly apply to the original proposal of Canetti et al. or the real-world implementations, but challenges the overall design philosophy. We leave as an interesting open question whether our attack can apply to the actual construction, or whether this step in the analysis can be fixed.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3120) | 2026-11-29
