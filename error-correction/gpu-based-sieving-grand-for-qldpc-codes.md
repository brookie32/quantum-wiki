---
title: "GPU-Based Sieving-GRAND for qLDPC Codes"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35136"
summary: "arXiv:2612.35136v1 Announce Type: new Abstract: Quantum low-density parity-check (qLDPC) codes promise lower physical-qubit overhead than surface codes, but their decoding remains a central bottleneck"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35136v1 Announce Type: new Abstract: Quantum low-density parity-check (qLDPC) codes promise lower physical-qubit overhead than surface codes, but their decoding remains a central bottleneck for fault-tolerant quantum computation. Iterative decoders, such as belief propagation (BP), are limited by short cycles and irregular structure, which motivates interest in search-based alternatives. This work presents a low-latency GPU-accelerated implementation of Sieving Guessing Random Additive Noise Decoding (Sieving-GRAND), a search-based method originally proposed for classical low-density parity-check codes, which is here adapted to decode IBM's bivariate bicycle quantum codes under code-capacity and circuit-level noise models. The decoder exploits the sparse structure of the parity-check matrix through a column scoring rule that incrementally admits candidate error positions into the search set. Adapting Sieving-GRAND to circuit-level noise amounts to extending it to irregular LDPC codes. This is done via an offset correction and a likelihood ratio criterion applied to the columns. The proposed decoder is compared with standard decoders, including a search-based decoder and BP and its variants, across five qLDPC matrices ranging from 72 to 784 physical qubits. Under code-capacity noise, the proposed decoders achieve a logical error rate (LER) that is competitive with that of the BP-based decoders and, in some cases, lower. Decoding times are consistently up to two orders of magnitude lower. Under circuit-level noise, our approach maintains a similar speed advantage at the cost of a higher LER. The likelihood ratio criterion reduces this gap at a decoding time below that of the reference decoders.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35136) | 2026-12-22
