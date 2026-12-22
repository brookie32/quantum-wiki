---
title: "TAU: Fast Secure Transformer Inference Using Only Generic MPC Correlations"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3542"
summary: "Transformers are central to modern AI, but secure inference over private inputs and proprietary models remains expensive. In arithmetic MPC, nonlinear layers are a major bottleneck. Existing approache"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Transformers are central to modern AI, but secure inference over private inputs and proprietary models remains expensive. In arithmetic MPC, nonlinear layers are a major bottleneck. Existing approaches either use function secret sharing (FSS), which obtains low online latency from function-specific dealer keys, or plain secret sharing, which relies on generic MPC correlations but incurs higher nonlinear costs. In this work, we present TAU, a secure transformer inference framework in plain secret sharing. At its core sits IntervalSelect, which compares one secret with n public thresholds by reusing one set of small digit-by-digit lookup tables built using only generic, input-independent MPC correlations. From IntervalSelect, we construct a GeLU protocol that uses 17.98× less communication than the state of the art in plain secret sharing (SHAFT, NDSS 2025). It is also 6.05–6.50× faster, with 7 rounds instead of 19. A second core contribution is RadixSoftmax, which improves on the same baseline's constant-round secure Softmax protocol. At length 128, it uses 51% fewer rounds and 16.43× less communication while maintaining substantially higher accuracy as the logit range widens. TAU achieves state-of-the-art performance for secure inference over complete transformers. On GPT-2 and BERT, it evaluates unmodified pretrained models while preserving their task accuracy. Compared with SHAFT, TAU reduces total latency by 2.90–4.02× on LAN and 2.51–3.58× on WAN, and communication by 2.31–4.33×. With fixed model weights, this reduction grows to 8.77–10.53× per query. Compared with Sigma (PoPETs 2024), TAU is 4.45–9.88× faster and uses 5.60–14.35× less communication. On Gemma 4 E4B, a next-token query at length 64 with fixed weights takes 31.59 s on LAN and sends at most 3.01 GiB per party.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3542) | 2026-12-22
