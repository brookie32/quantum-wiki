---
title: "Syndrome-Verified Neural Pre-Decoding for Quantum Error Correction"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34430"
summary: "arXiv:2612.34430v1 Announce Type: new Abstract: Practical fault-tolerant quantum computing requires decoders that combine high logical accuracy with low per-shot overhead under realistic circuit-level"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34430v1 Announce Type: new Abstract: Practical fault-tolerant quantum computing requires decoders that combine high logical accuracy with low per-shot overhead under realistic circuit-level noise. However, classical algorithmic decoders repeatedly run costly iterative inference or algebraic search even on recurring local fault patterns, whereas standalone neural decoders rely on large models and massive training budgets while producing logical predictions that cannot be verified against the observed syndrome. Here we present a syndrome-verified, backend-agnostic neural pre-decoding framework operating directly on the circuit-level detector error model (DEM). Using a compact message-passing network (sim 1.7imes10^5 parameters) restricted to K-hop active subgraphs around fired detectors, the pre-decoder estimates mechanism-level fault posteriors at a computational cost that scales with active syndrome volume rather than full decoding-graph size. Through a commit-or-defer routing rule (CoD), thresholded candidates are committed without invoking the backend (either directly or after lightweight posterior-guided local repair) only when they yield zero syndrome residual on the full DEM, while unresolved rare shots are deferred to a classical decoder guided by the same soft posteriors. Across 20 circuit-level benchmark configurations spanning bivariate bicycle (BB), random quantum Tanner, rotated surface, and triangular colour codes paired with BP-OSD, Relay-BP, and MWPM, CoD lowers the mean logical error rate (LER) in all 20 settings at p=0.002 (by up to 48.5%) while removing 90.4%-99.8% of backend calls. In our circuit-level comparisons with transformer decoders, CoD achieves lower observed LER with substantially fewer training samples. Trained on roughly 3imes10^6 shots per model, it outperforms full-graph neural message passing on BB72 and BB144 under code-capacity noise with 42-56x fewer neural inference FLOPs.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34430) | 2026-12-22
