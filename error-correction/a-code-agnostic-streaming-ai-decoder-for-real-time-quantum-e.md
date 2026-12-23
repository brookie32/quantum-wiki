---
title: "A code-agnostic streaming AI decoder for real-time quantum error correction"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33981"
summary: "arXiv:2612.33981v1 Announce Type: new Abstract: Realizing fault-tolerant quantum computation will require accurate real-time decoders and ongoing code innovation. However, many decoders target just on"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33981v1 Announce Type: new Abstract: Realizing fault-tolerant quantum computation will require accurate real-time decoders and ongoing code innovation. However, many decoders target just one code family, operate offline, or process every detector even when few events occur. To address these limitations, we introduce the Generalized Sparse Mamba Decoder (GSMD), a neural decoder for real-time streaming across diverse codes. It processes sparse sequences of detection events in linear time, avoiding the quadratic cost of full self-attention. We train its selective state-space models using the circuit's detector error model to capture memory-experiment event correlations. In simulations of 120 syndrome extraction rounds under SI1000 circuit-level noise, the same architecture decodes surface, color, and bivariate bicycle codes at 3.9 to 18.3~mus per round on one NVIDIA GB200 GPU, faster than all matched GPU baselines. GSMD is less accurate than offline TCBP-JOBS, but decodes 2.8x to 90.2x faster. On the surface code, GSMD lowers the logical error rate by up to 68% relative to uncorrelated minimum-weight perfect matching and outperforms correlated matching through~d=7. On the superdense color code, its mean logical error rate is 67% to 85% lower than that of Chromobius at~d=5 to~11. On the~[[72,12,6]] bivariate bicycle code, it achieves 83 times the throughput of sliding-window Relay-BP at a 37% higher logical error rate, and with 64 parallel blocks the compute cost falls to 0.24~mus per logical qubit per round. On experimental data from Google's Sycamore and Willow processors, three-model ensembles match or outperform tensor-network decoding at~d=3 and~5 and come within 1% of the Libra decoder at~d=7 in the~X-basis. These results demonstrate that a single sparse architecture with linear attention can decode fundamentally distinct quantum codes with competitive accuracy in real-time.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33981) | 2026-12-22
