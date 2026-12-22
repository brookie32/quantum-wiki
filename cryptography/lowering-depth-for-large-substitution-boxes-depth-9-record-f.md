---
title: "Lowering Depth for Large Substitution Boxes: Depth-9 Record for AES over {AND, XOR, XNOR}"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3520"
summary: "Substitution boxes (SBoxes) are the non-linear part of many ciphers, so a circuit of low depth for an SBox is desirable. Our method lowers the depth of 7-bit and 8-bit SBox circuits from the lookup ta"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Substitution boxes (SBoxes) are the non-linear part of many ciphers, so a circuit of low depth for an SBox is desirable. Our method lowers the depth of 7-bit and 8-bit SBox circuits from the lookup table alone, over pure bases of AND, XOR, XNOR and NOT gates with maximum fan-in two or three. Its first three passes keep a form we call Maximal Homogeneous Layering (MHL), for which we prove a depth bound; the fourth pass factors common products to go below it. For the Advanced Encryption Standard (AES) SBox, we obtain depth 9, counting every gate as one level, at AND-depth 3 with 975 gates over 2-fan-in gates, one level below the MHL bound of 10. Over a mixed basis with complemented-input gates, published circuits reach depth 9 (Jia et al., TCHES 2026; 10 when each input inversion is a level) and 12 (Kim et al., TCHES 2026); over the pure basis the least published depth is 11, and 13 at AND-depth 3 (14 for the circuit of Hadžić and Bloem, TCHES 2025). Over 3-fan-in gates we obtain depth 7 at AND-depth 2; both AND-depths attain the algebraic-degree bound. Our method also lowers the depth of the SM4 SBox from 19 (Saarinen, SECRISC-V 2020) and 16 (Volokitin, ePrint 2026) to 9 and that of the SNOW3G SQ SBox from 22 (Sun et al., TCHES 2026) to 9.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3520) | 2026-12-21
