---
title: "When AI Sees Ghosts: Laser-Induced Misclassification on an NVIDIA AI Accelerator"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3536"
summary: "Deep learning inference is increasingly offloaded to dedicated hardware accelerators such as NVIDIA GPUs, which deliver remarkable efficiency but also expand the physical attack surface available to a"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Deep learning inference is increasingly offloaded to dedicated hardware accelerators such as NVIDIA GPUs, which deliver remarkable efficiency but also expand the physical attack surface available to adversaries. This paper presents the first experimental study of Laser Fault Injection (LFI) applied directly to an NVIDIA Jetson Nano System-on-Chip (SoC) with the goal of inducing misclassification in a deep learning model at inference time. We characterise the chip’s electromagnetic (EM) side- channel leakage to identify the prediction window, perform silicon thinning from ≈ 400 µm to ≈ 160 µm to enable effective back-side laser illumination, and use synchronised laser pulses to corrupt on-chip computations. Targeting an MLP trained on MNIST, we demonstrate reproducible misclassification — e.g., an input digit “7” is consistently misread as “0” or “2” — without prior knowledge of model weights, and report collateral anomalies such as timeouts and invalid DGEMM argument errors. We propose hardware and software countermeasures, including a dummy- layer obfuscation scheme, to harden AI accelerators against physical fault attacks.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3536) | 2026-12-22
