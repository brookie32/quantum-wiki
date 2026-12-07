---
title: "SynQBench: Hardware-Grounded Synthetic Benchmarks for Neural Quantum Error Correction Decoders"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07034"
summary: "arXiv:2612.07034v1 Announce Type: new Abstract: Neural decoders for quantum error correction (QEC) rely heavily on synthetic data for both training and evaluation. However, the field currently lacks s"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07034v1 Announce Type: new Abstract: Neural decoders for quantum error correction (QEC) rely heavily on synthetic data for both training and evaluation. However, the field currently lacks standardized, hardware-grounded benchmarks. Consequently, existing studies commonly depend on custom datasets with simplified noise assumptions, compromising the data quality and limiting the hardware relevance of resulting conclusions. In this work, we introduce SynQBench, a hardware-grounded synthetic benchmark for neural QEC decoders. SynQBench integrates device-dependent physical profiles and empirical calibrations into a circuit-aware noise model, enabling the scalable generation of faithful, labeled syndrome data. We validate the statistical fidelity of SynQBench against Google's Willow processor measurements, achieving an 8.2imes reduction in the mean absolute error of detector-event rates relative to the widely used SI1000 model, alongside closer agreement with hardware spatial and temporal correlations that persists even after enhancing baselines with calibration. Furthermore, we demonstrate dual downstream value of SynQBench across the decoder development lifecycle: training on SynQBench reduces hardware logical error rates by 30.6 to 52.5% relative to conventional baselines, and by 12.6 to 18.7% relative to their calibrated versions, across four decoder architectures, while evaluating on SynQBench narrows the sim-to-real gap in logical error rate by more than 16imes across 24 trained decoders and ranks them nearly as the hardware does. Together, these results position SynQBench as a standardized, hardware-grounded foundation for reproducible neural QEC decoder development and assessment.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07034) | 2026-12-07
