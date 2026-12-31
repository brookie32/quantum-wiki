---
title: "SAT Modeling of Low-Latency S-box Search"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3676"
summary: "Existing research on low-latency S-boxes has made substantial progress in two closely related directions: optimizing the hardware implementation of known S-boxes and using automated tools to search fo"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Existing research on low-latency S-boxes has made substantial progress in two closely related directions: optimizing the hardware implementation of known S-boxes and using automated tools to search for new S-boxes. However, obtaining a scalable framework that performs direct synthesis of new S-boxes while simultaneously enforcing strict circuit-depth constraints and relevant cryptographic properties remain challenging. In this work, we formulate the latency estimation of S-boxes, introduced by Rasoolzadeh [ToSC 2022] as the hardware latency of Boolean functions over the basis {INV, NAND, NOR}, by presenting a framework based on novel SAT modeling. Our framework leads to an automated search tool for discovering cryptographically significant S-boxes while maintaining low latency. The highlights of our results are theoretical upper and lower bounds on the latency of a Boolean function under the basis {INV, NAND, NOR}, the proposition of a 5-bit S-box with the best cryptographic properties, outperforming the Ascon S-box in terms of differential uniformity, boomerang uniformity, and algebraic degree while maintaining the same latency complexity. We also determine the latency complexity (upper bound) of some known 6-bit and 7-bit S-boxes, which had remained an open problem in the literature.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3676) | 2026-12-30
