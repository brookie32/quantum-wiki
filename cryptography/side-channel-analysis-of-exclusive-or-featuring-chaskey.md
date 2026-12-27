---
title: "Side-Channel Analysis of Exclusive-OR (Featuring CHASKEY)"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3639"
summary: "An Add-Rotate-Xor cipher places its only non-linearity in modular addition. We study the initial Exclusive-OR of the message with the key as a side-channel target. The standard correlation power analy"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

An Add-Rotate-Xor cipher places its only non-linearity in modular addition. We study the initial Exclusive-OR of the message with the key as a side-channel target. The standard correlation power analysis recovers each sub-key only up to a sign, that is a value and its bitwise complement, and one would hope that a stronger distinguisher removes this ambiguity. We show that the ambiguity is a property of the operation and not of the distinguisher. The Exclusive-OR is affine, so the complement key yields an affine image of the true prediction; correlation, mutual information and distance correlation all score a value and its complement equally. The three do not tie for the same reason. Correlation ties only because it ranks by magnitude, so an attacker who fixes the polarity of the channel resolves the sign, and on our traces the leakage of the plaintext alone supplies that polarity. Mutual information and distance correlation are blind to the relabeling itself, so the tie is exact. Only a non-affine operation breaks it, and in an Add-Rotate-Xor cipher the modular adder is that operation. We evaluate on real electromagnetic and power traces of CHASKEY. The three distinguishers recover the first key word up to the sign on the electromagnetic traces and one key byte on the noisier power traces, and each leaves the sign tied.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3639) | 2026-12-25
