---
title: "Fast and accurate neural triage decoding of ultra-high-rate quantum LDPC codes"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2610.40490"
summary: "arXiv:2610.40490v2 Announce Type: replace Abstract: Quantum error correction is essential for fault-tolerant quantum computing. High-rate quantum low-density parity-check (qLDPC) codes have emerged as"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2610.40490v2 Announce Type: replace Abstract: Quantum error correction is essential for fault-tolerant quantum computing. High-rate quantum low-density parity-check (qLDPC) codes have emerged as a promising approach to reducing the substantial physical qubit overhead of quantum error correction, enabling encoding rates above 1/2 in blocks of about 1,000 physical data qubits. However, their practical implementation requires decoders that combine high accuracy with low latency to keep pace with quantum hardware. Existing decoders of high-rate qLDPC codes can achieve high accuracy but often incur substantial computational latency, whereas neural network decoders have yet to be demonstrated for such codes. Here, we introduce neural triage decoding, a general framework that uses syndrome consistency to adaptively allocate neural computation. A local neural message-passing network rapidly predicts error corrections, additional iterations reduce residual syndrome violations, and a rarely invoked diversification stage searches for consistent corrections to the remaining shots. We show that exttt{Triage} decodes diverse ultra-high-rate qLDPC codes, including lifted-product, Mitten, and Kasai codes encoding up to several hundred logical qubits. It achieves state-of-the-art accuracy, outperforming strong algorithmic decoders while reducing decoding latency by roughly one to two orders of magnitude. Our framework is inspired by a rigorous analysis of the exact bitwise marginal decoder, revealing a distance-independent syndrome-inconsistent error floor. In addition, exttt{Triage} generalizes without retraining to unseen numbers of measurement rounds and remains robust to mismatched error priors, demonstrating that it learns local, transferable decoding rules. Our results establish adaptive neural decoding as a promising route towards fast, accurate, and scalable quantum error correction in the near term.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2610.40490) | 2026-12-23
