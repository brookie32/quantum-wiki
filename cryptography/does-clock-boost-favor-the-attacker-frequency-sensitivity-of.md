---
title: "Does Clock Boost Favor the Attacker? Frequency Sensitivity of VDF and Proof-of-Work Client Puzzles"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3615"
summary: "Client puzzles defend servers against denial of service by pricing requests in computation time. That time depends on the solver core's frequency state, which difficulty analyses omit. A continuously "
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Client puzzles defend servers against denial of service by pricing requests in computation time. That time depends on the solver core's frequency state, which difficulty analyses omit. A continuously solving attacker keeps its cores boosted, whereas an occasional legitimate client starts at or below the base frequency. We give, to our knowledge, the first measurement of this advantage, comparing a verifiable delay function (VDF) with Tor's Equi-X proof of work on one core of a firmware-managed Intel Xeon server. There, a cold core slows the client by median factors of 1.867 (VDF) and 1.856 (Equi-X) over 299 valid cycles each (ratio 1.006, 95% confidence interval 1.004–1.007). Equi-X, though memory-oriented, is indistinguishable from the VDF within about 1% on this core, which we attribute to its 1.8 MiB working set fitting within the core's 2 MiB private second-level cache. The attacker's per-core advantage is about 1.86× with few cores loaded and 1.29× with all loaded, assuming the plateau observed under heavy package load. A server must therefore either admit up to that factor more attack traffic per core than it intended or make cold clients wait longer by the same factor. Under a step model of the boost, the ratio of expected client-to-attacker solve times is 1.54× at Tor effort 1,400 and 1.11× at the 10,000 client cap. These values scale with the cold phase: 7.7 s here, at least three times longer under heavy, uncontrolled load from another user. Client processors under operating-system or hardware frequency control are expected to ramp far faster, shrinking the penalty. The time on which a puzzle's security rests is thus set by the hardware state of each party as well as by the difficulty parameter. A security model for time-priced puzzles must therefore cover the processor, its architecture and the load of other tenants on a shared host, and the difficulty must be calibrated for their worst case.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3615) | 2026-12-24
