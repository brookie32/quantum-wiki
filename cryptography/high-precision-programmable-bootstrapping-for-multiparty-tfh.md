---
title: "High-Precision Programmable Bootstrapping for Multiparty TFHE with Automorphism-Based Blind Rotation"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3507"
summary: "In multiparty TFHE, aggregating independently sampled secret shares generally reduces the precision of programmable bootstrapping (PBS) at fixed parameters. Existing techniques, such as Meta-PBS and e"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

In multiparty TFHE, aggregating independently sampled secret shares generally reduces the precision of programmable bootstrapping (PBS) at fixed parameters. Existing techniques, such as Meta-PBS and extended bootstrapping (EBS), can compensate for this loss, but their CMux-based blind rotations require additional computation or larger evaluation keys as the number of parties increases. We adapt Meta-PBS and EBS to automorphism-based blind rotation, yielding AutoMeta and AutoEBS, respectively. AutoMeta exploits the small refinement digits of Meta-PBS to perform each refinement rotation with at most one key switch for bases two through five. AutoEBS exploits the subring structure of the secret to perform blind rotation in an extended ring using a traversal computed in the original ring and the corresponding key-switching keys. We further reduce the size of its bootstrapping keys using a signed-digit representation of the masks. We also adapt sequential key generation to both constructions and analyze its privacy and noise. At 128-bit security, AutoMeta achieves single-threaded latencies of 34.8 ms and 122.9 ms for 4-bit and 8-bit PBS, respectively, with sixteen parties and ternary shares. AutoMeta is 21 times as fast as EBS with indicator keys at 4 bits and 25 times as fast as CMux-based Meta-PBS at 8 bits, while its 4-bit latency is only 1.75 times that of its single-party counterpart. By sharing the cost of precision extension across multiple functions of the same input, AutoEBS evaluates each additional Boolean function of a 4-bit input in 1.4–1.7 ms, compared with 7.4–17.2 ms for AutoMeta without lookup-table packing, across two to sixteen parties with ternary shares.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3507) | 2026-12-21
