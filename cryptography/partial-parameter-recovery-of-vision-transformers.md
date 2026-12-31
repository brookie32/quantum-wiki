---
title: "Partial Parameter Recovery of Vision Transformers"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3678"
summary: "At CRYPTO 2020, Carlini et al. introduced a cryptanalytic method for extracting fully connected ReLU networks. Recently, researchers have applied parameter recovery methods to large language model arc"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

At CRYPTO 2020, Carlini et al. introduced a cryptanalytic method for extracting fully connected ReLU networks. Recently, researchers have applied parameter recovery methods to large language model architectures, focusing mainly on causal decoders such as GPT-2, Pythia-14M and LLaMA-style models. We study the Vision Transformer (ViT), which is a widely used vision encoder with bidirectional self-attention. In each block, a tokenwise multilayer perceptron (MLP) follows the multi-head attention layer. Recovering the encoder's parameters from image queries poses three challenges. An unknown patch embedding maps pixels to vectors the attacker cannot set directly. The initial class token (CLS) is fixed. Bidirectional attention lets the background affect the input to the first MLP even at a fixed patch. In this work, we propose the first cryptanalytic model extraction attack for partial recovery of ViT parameters from image queries that return final token features. After estimating the input subspace and the readout, we use scaled basis vectors in this subspace and their sums to recover the patch projection up to scale. At fixed patches, leading MLP terms cancel across backgrounds at large scales. We use the resulting output differences to fit the bidirectional attention heads and initial CLS direction. To order the blocks, we adjust a target patch to match an unknown MLP's input across backgrounds. The next group of attention heads must read the same target direction, which helps us determine the order of the encoder blocks. The next group lets us infer the current block's output directions. We use three residual lengths per direction to calibrate the attention bias and two to recover a shared MLP update from nonparallel output rays. We then fit the initial CLS length to match the CLS directions entering the second block across backgrounds. We evaluate four- and six-block ViT-Tiny reconstructions with fixed head groups. On 2,048 bounded images per fit, the pooled relative feature errors are 2.72e-7 and 2.46e-7, respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3678) | 2026-12-30
