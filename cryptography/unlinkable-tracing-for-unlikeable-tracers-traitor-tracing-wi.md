---
title: "Unlinkable Tracing for Unlikeable Tracers: Traitor Tracing with Policy-Based Distributed Tracing"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3673"
summary: "We study traitor tracing when the ability to trace is sensitive but the tracers are simultaneously untrusted. To this end, we consider an extension of traditional traitor tracing which satisfies the f"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

We study traitor tracing when the ability to trace is sensitive but the tracers are simultaneously untrusted. To this end, we consider an extension of traditional traitor tracing which satisfies the following additional properties: - The tracing key is distributed among a set of tracers with respect to a monotone tracing policy P. - Semantic security holds against an adversary with all tracing keys. - Adversaries without an authorized set of tracing keys are unable to trace. To capture this last requirement, we introduce a new property of unlinkability for traitor tracing systems, which augments user decryption keys with a rerandomization algorithm and adds the security guarantee that any unauthorized set of tracers cannot distinguish between rerandomized keys (and hence arbitrary decoder boxes made from these keys) originating from different users. We present a non-compact construction (with system parameters growing with the number of decryption keys) of unlinkable traitor tracing from bilinear groups and a compact construction from indistinguishability obfuscation and bilinear groups, both for arbitrary monotone circuit policies.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3673) | 2026-12-30
