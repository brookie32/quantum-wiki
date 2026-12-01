---
title: "SPEAR: End-to-End Exact Extraction of Deep Convolutional Neural Networks Assisted by Distillation"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3110"
summary: "Cryptanalytic parameter extraction exploits derivative discontinuities at critical points to recover network parameters from black-box observations. However, on deep convolutional neural networks (CNN"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

Cryptanalytic parameter extraction exploits derivative discontinuities at critical points to recover network parameters from black-box observations. However, on deep convolutional neural networks (CNNs), this goal is hindered by the high cost of searching for critical points and the difficulty of assigning them to the correct channels. In this paper, we present SPEAR, a progressive framework for cryptanalytic parameter extraction assisted by distillation. First, we introduce a patch-disguide distillition method, a data-free distillation procedure that diversifies the patch directions entering the next layer to be extracted. Together with the freezing of extracted layers, it improves layer-wise channel alignment between the surrogate and target. Then, after selecting a surrogate, SPEAR constructs the surrogate-guided critical-point search strategy. It starts from surrogate critical points and searches along their input-space normals with progressively increasing radii to locate target critical points. Following the existing layer filters, a surrogate-informed posterior directional-fingerprint test checks whether the located points belong to the same target channel. Furthermore, we design an activation-aware search enhancement method, which uses surrogate activation statistics to select more effective input distributions and directed patch coverage to target poorly covered patch coordinates. These mechanisms facilitate critical-point search and extraction for sparsely activated channels. In experiments, SPEAR achieves high-precision end-to-end extraction on CNNs with different architectures. Specifically, On a 6-layer CNN (5 Conv - 1 FC), SPEAR reduces extraction queries by 29.68imes, retaining a 7.99imes advantage after including distillation compared to the state of the art scheme. Moreover, a 8-layer CNN (8 Conv) is also end-to-end recovered within 2^{26.31} target queries.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3110) | 2026-11-29
