---
title: "VAMOS: Improving VOLEitH Arithmetic Mixing with Only Standard Assumptions"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3603"
summary: "Zero-knowledge proofs based on the VOLE-in-the-Head (VOLEitH) paradigm (Baum et al., CRYPTO’23) enable fast proving and non-interactive public verification, using only symmetric-key primitives such as"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Zero-knowledge proofs based on the VOLE-in-the-Head (VOLEitH) paradigm (Baum et al., CRYPTO’23) enable fast proving and non-interactive public verification, using only symmetric-key primitives such as PRGs and hash functions. Applying VOLEitH to complex applications, however, requires efficient mixed arithmetic—the ability to combine operations over a large arithmetic field and the Boolean field. Such mixed arithmetic is common in real-world computations, e.g., ML inference. Existing approaches face a tradeoff: they either incur expensive cut-and-choose-style cross-field consistency checks (Baum et al., CCS’21 and Aranha et al., S&P’26) or rely on specialized low-degree PRG heuristics beyond the assumptions required by VOLEitH (Agarwal et al., EUROCRYPT’25). In this work, we break this tradeoff. We present VAMOS, a new mixed-arithmetic VOLEitH construction that avoids both costly cut-and-choose and specialized low-degree PRGs, relying only on the standard assumptions required by VOLEitH. Our key observation is that VOLEitH’s correlation-generation mechanism already contains the structure needed to couple the arithmetic and Boolean fields. We exploit this structure to generate consistent correlations and efficiently transform them into doubly authenticated bits. We implement VAMOS and evaluate it on representative mixed-arithmetic applications. Our experiments show that, compared with the state of the art, VAMOS substantially reduces proving time and, over high-bandwidth LANs, achieves lower proof-delivery latency.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3603) | 2026-12-24
