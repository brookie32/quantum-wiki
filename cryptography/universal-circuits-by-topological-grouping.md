---
title: "Universal Circuits by Topological Grouping"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3330"
summary: "A universal circuit hides the topology and gate placement of a private target circuit while keeping its external input and output positions fixed. For Boolean circuits with fan-in and fan-out at most "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

A universal circuit hides the topology and gate placement of a private target circuit while keeping its external input and output positions fixed. For Boolean circuits with fan-in and fan-out at most two, we exploit this internal placement freedom to simulate any target of public budget n=s+g+t vertices using frac32 nlog n+O(nloglog n) binary AND gates under free XOR. This halves the 3nlog n leading coefficient of the state-of-the-art two-network construction of Liu et al. at matched vertex budgets, and lies within a factor of 1.5 of a worst-case counting lower bound for simulators using at most one program bit per AND gate plus O(n) bits. When a public cutwidth bound wgemax(2,s) is available, a segmented variant achieves frac32 nlog w+O(nloglog(4w)) AND gates; if every gate has two occupied input pins, w=max(2,2s) suffices for every topological order. Because the asymptotic construction carries a large local overhead at practical sizes, we further design a unified 25-AND five-port box that simulates either three linked gates or two arbitrary gates, yielding a global circuit of at most frac52 nlog n+O(n) ANDs with no width disclosure. We compile and functionally verify both global and segmented constructions end-to-end on seven Bristol Fashion circuits. On AES-128 and SHA-256 compression, the zero-leakage global design reduces AND count by 12.88% and 12.79% relative to a matched ungrouped global baseline; disclosing a cutwidth cap raises these savings to 22.45% and 23.96%, respectively, at higher AND depth.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3330) | 2026-12-12
