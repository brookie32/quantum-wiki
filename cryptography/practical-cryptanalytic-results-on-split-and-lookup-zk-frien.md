---
title: "Practical Cryptanalytic Results on Split-and-Lookup ZK-Friendly Hash Functions: Tip5, Tip4, Tip4', and Monolith"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3327"
summary: "We report 104 practical cryptanalytic results for four deployed Split-and-Lookup (S&L) ZK-friendly hash function families, namely Monolith, Tip4, Tip4', and Tip5, covering all seven official parameter"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We report 104 practical cryptanalytic results for four deployed Split-and-Lookup (S&L) ZK-friendly hash function families, namely Monolith, Tip4, Tip4', and Tip5, covering all seven official parameter sets over p_{64}=2^{64}-2^{32}+1 and p_{31}=2^{31}-1. Every result was computed exclusively on standard x86-64 CPU hardware and independently verified against zero-dependency reference implementations and official full-round known-answer tests (KATs). All 104 results require between milliseconds and at most 10.9 hours of wall-clock time on these CPUs. Full-digest collisions were found in 4.9--16.1 seconds, and even the hardest cases, namely full 256-bit fixed-IV collisions and variable-length collisions, completed within 7.1--10.9 hours. Across multiple flagship settings, these results extend practical cryptanalysis by one additional round over the best previously published attacks. In this preliminary version, we present these results in detail. However, we did not find any practical cryptanalytic attack on their full-round instances (5 rounds for Tip5/Tip4/Tip4' and 6 rounds for Monolith-64/31).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3327) | 2026-12-12
