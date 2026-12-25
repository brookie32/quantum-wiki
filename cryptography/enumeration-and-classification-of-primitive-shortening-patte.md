---
title: "Enumeration and Classification of Primitive Shortening Patterns in s-XOR Circuits"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3568"
summary: "In a sequential XOR circuit, swapping adjacent commuting gates can bring separated gates together and expose a shorter implementation. In this paper, we study the primitive shortening patterns underly"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

In a sequential XOR circuit, swapping adjacent commuting gates can bring separated gates together and expose a shorter implementation. In this paper, we study the primitive shortening patterns underlying these reductions. First, we prove that a primitive pattern of m ge 4 gates and any shortest replacement together use at most m-1 wires. For each such m, enumeration on m-1 wires therefore yields the same classes as enumeration on any larger number of wires. Second, we enumerate primitive patterns of lengths three through ten up to wire renaming and commutation. On four to eight wires, we classify the patterns that attain the wire bound into eleven families according to the arrangement of their gates. A separate enumeration on nine wires shows that these families cover all 1,036 classes of ten-gate patterns that attain the bound. We apply the resulting rules to published circuits for cryptographic linear layers and use randomized block resynthesis to explore further reductions. As a result, we obtain lower s-XOR gate counts than previously reported for 12 matrices, including an 89-gate implementation of AES MixColumns.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3568) | 2026-12-23
