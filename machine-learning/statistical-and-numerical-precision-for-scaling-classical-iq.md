---
title: "Statistical and numerical precision for scaling classical IQP training on GPUs"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35464"
summary: "arXiv:2612.35464v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits can be trained classically with the maximum mean discrepancy (MMD), even when sampling from them is"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35464v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits can be trained classically with the maximum mean discrepancy (MMD), even when sampling from them is conjectured to be hard. Each training step estimates the loss from two Monte Carlo averages, drawing reference samples for circuit expectations and observables for the kernel, while floating-point precision governs rounding error. In practice, however, counts are chosen heuristically and arithmetic is kept at full precision. Here we derive data-driven sampling counts and relate the required numerical precision to the loss attainable with finite data. Drawing as many reference samples as training points matches the worst-case standard error of the targets, while the effective dimensionality of the data under the kernel sets how many observables are needed. Most published IQP models we study use fewer reference samples and more observables than these scales prescribe. For the arithmetic, we show that training can use the low-precision tensor cores of modern graphics processing units (GPUs). Combining 16-bit (fp16) forward and 4-bit (NVFP4) backward inputs raises final MMD^2 by a median of at most 2.6% relative to fp32 across our benchmarks, while accelerating 1024-qubit training steps by 3.3imes to 4.5imes on NVIDIA Blackwell GPUs. Because the observable count applies to any sampled-observable MMD objective and mixed precision transfers to other classically trainable models, such as spectral Born machines, these results make large-scale classical training of quantum generative models practical on existing GPUs.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35464) | 2026-12-22
