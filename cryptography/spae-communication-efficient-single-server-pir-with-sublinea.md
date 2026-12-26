---
title: "SPAE: Communication-Efficient Single-Server PIR with Sublinear Computation"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3619"
summary: "Low communication and computation costs are essential to deploying private information retrieval (PIR) in privacy-preserving applications at scale. To achieve sublinear server computation, a prominent"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Low communication and computation costs are essential to deploying private information retrieval (PIR) in privacy-preserving applications at scale. To achieve sublinear server computation, a prominent line of work relies on client-held private hints. Such schemes typically require costly periodic preprocessing to regenerate hints after a limited number of queries. ESCAPE eliminates this requirement through on-the-fly hint refreshes, but still incurs substantial online communication. To address this bottleneck, we present SPAE, a single-server PIR protocol that achieves low communication and sublinear amortized server computation without periodic preprocessing. It attains a near-optimal tradeoff between client storage and server computation with constant amortized download overhead. Experimental results show that SPAE retrieves a record from a 64 TiB database of 8-KiB records using only 19 KiB of online communication. Including hint refreshes, amortized communication is 43.94 KiB per query—a 771.39× reduction over ESCAPE and a 1.61× reduction over state-of-the-art logarithmic-communication PIR. SPAE also avoids a full-database download during preprocessing, requiring only 6.25 TiB of offline communication for the 64 TiB database. The design of SPAE centers on a dual-sum hint construction and a new random RGSW generator, which also yields RVIA, a non-interactive single-server random-index PIR protocol.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3619) | 2026-12-24
