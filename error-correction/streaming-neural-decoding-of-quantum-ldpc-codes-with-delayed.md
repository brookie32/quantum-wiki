---
title: "Streaming Neural Decoding of Quantum LDPC Codes with Delayed Erasures Information"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16311"
summary: "arXiv:2612.16311v1 Announce Type: new Abstract: Atom loss provides a valuable source of error information for fault-tolerant neutral-atom quantum computing. In practice, however, loss is often detecte"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16311v1 Announce Type: new Abstract: Atom loss provides a valuable source of error information for fault-tolerant neutral-atom quantum computing. In practice, however, loss is often detected only at readout, leaving its occurrence time and associated error propagation uncertain. Here we introduce exttt{LA-CNN}, a loss-aware neural decoder that directly infers logical errors from syndromes and delayed erasure heralds, eliminating the need for shot-dependent error-model reconstruction and iterative decoding. In circuit-level simulations of the bcode{} bivariate bicycle quantum LDPC code, exttt{LA-CNN} achieves a per-round, per-logical-qubit error rate of 3.9imes 10^{-8} at a physical error rate of 10^{-3} with a 60% loss fraction, outperforming uniform-mixture Relay-BP by a factor of 4.4 and approaching the performance of an oracle decoder with access to exact loss timing. A fixed computational graph enables single-shot decoding of six syndrome rounds on a consumer GPU with a mean latency of 0.249,ms and a 99th-percentile latency of 0.306,ms. Furthermore, stateless sliding-window inference sustains decoding over 9,216 rounds with constant inference memory and no appreciable degradation in the effective per-round logical error rate. These results demonstrate the potential of learned decoding to reconcile accuracy, predictable latency, and continuous operation in loss-dominated, high-rate quantum error correction.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16311) | 2026-12-11
