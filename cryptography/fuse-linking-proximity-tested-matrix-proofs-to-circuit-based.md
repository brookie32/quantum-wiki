---
title: "FUSE: Linking Proximity-Tested Matrix Proofs to Circuit-Based Proofs of Transformer Inference"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3324"
summary: "LAMP proves large matrix products by checking Freivalds folds at sampled positions of committed Reed–Solomon encodings, and it proves faster than circuit-based baselines. Using it inside an end-to-end"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

LAMP proves large matrix products by checking Freivalds folds at sampled positions of committed Reed–Solomon encodings, and it proves faster than circuit-based baselines. Using it inside an end-to-end proof of transformer inference, however, requires linking the encoded words of every product to the operands of a frontend proof that handles the non-linear layers. The natural all-column link is exact but costs one pairing term and one transmitted commitment per codeword column, and its cost grows with model depth. We present FUSE, which removes this overhead. Its core is FoldBridge: the frontend recomputes the Freivalds folds from its raw operands, and the sampled checks already performed by the backend then certify that the encoded words encode those operands. The bridge adds no sampled check, has verification cost independent of the codeword length, and lets the queries be sampled together with the folding challenges. We extend LAMP to rectangular products and design two further optimizations, which we prove sound: a one-time certificate for model weights, which we implement, and one mixed-height tree for all products, whose savings we count. We prove that the composed protocol is complete, sound with the error of a single product, and zero knowledge, and that its Fiat–Shamir transform with a proof of work is sound in the random-oracle and algebraic group models. On a reduced GPT-2 Medium block, FoldBridge reduces verification from 11.82 to 2.09 seconds and the response by 3.3× against a baseline without redundant openings, with no measurable change in online time. Using R-LAMP only for weight products, our recommended configuration takes 24% less online time than per-product Freivalds circuits and 17–40% less than merged ones, which verify in milliseconds instead of 1.25 seconds.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3324) | 2026-12-12
