---
title: "PQForge: Unified Implementation, Benchmarking, and Optimization of NGCC Post-Quantum Candidates on ARM and RISC-V"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3496"
summary: "China's Next-generation Commercial Cryptographic Algorithms (NGCC) program lists 119 post-quantum candidates, yet no open, systematic optimization and measurement corpus for them exists. We present PQ"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

China's Next-generation Commercial Cryptographic Algorithms (NGCC) program lists 119 post-quantum candidates, yet no open, systematic optimization and measurement corpus for them exists. We present PQForge, an open framework that wires all 119 into one build, one known-answer-test harness and one paired measurement protocol, and use it to optimize and measure them on ARM (Apple M4 Pro) and RISC-V (SpacemiT K3, RVA23 vector crypto): 118 candidates and 576 parameter sets on ARM, 104 and 503 on RISC-V, plus heap, stack, resident-set and size data for 1087 optimized configurations (584 on ARM, 503 on RISC-V). Against each platform's own reference baseline, median end-to-end gains are 2.19× on ARM and 3.05× on RISC-V, reaching 606× and 174× respectively. The contributions are an open framework and optimization corpus covering nearly the whole candidate set on both targets; an ISA-feature analysis; an algorithm-level analysis organized by bottleneck class; and selection rules for future implementations. Three corpus-level results stand out: widening lanes is not itself an optimization on a throughput-limited vector unit; the largest headroom is invisible to a function-level profile, because reference code decomposes primitives below the granularity at which the ISA exposes instructions; and neither reference slowness, assumption family, nor the candidate itself is the right unit of prediction — within-family spread exceeds between-family differences by one to two orders of magnitude, a single candidate's own parameter sets differ by up to 48×, and the most widely declared cryptographic extensions are the least productive. Appendix A tabulates all 576 published parameter sets with before/after times and speedups on both targets. Everything is released under Apache-2.0 at https://github.com/zny666/NGCC-PQForge.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3496) | 2026-12-21
