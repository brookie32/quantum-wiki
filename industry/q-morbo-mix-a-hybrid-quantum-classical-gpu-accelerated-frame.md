---
title: "Q-MORBO-Mix: A Hybrid Quantum-Classical, GPU-Accelerated Framework for High-Dimensional, Low-Data, Mixed-Variable Multi-Objective Bayesian Optimization"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "industry"
tags: [industry, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26494"
summary: "arXiv:2612.26494v1 Announce Type: cross Abstract: Expensive engineering simulations in aerospace, turbomachinery, and computer experiments frequently combine heterogeneous mixed variables (continuous,"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26494v1 Announce Type: cross Abstract: Expensive engineering simulations in aerospace, turbomachinery, and computer experiments frequently combine heterogeneous mixed variables (continuous, ordinal integer, unordered categorical, and binary), non-convex multi-objective Pareto fronts, dimensionalities D = 2-200+, and tight budgets (N = 10-100). Existing Bayesian optimization (BO) and QUBO methods fail when all six demands coexist due to high-dimensional distance concentration, bit explosion from binary-expanding continuous coordinates, O(2^n) statevector QAOA memory walls, and non-convex Pareto omission under linear scalarization. We introduce Q-MORBO-Mix, a unified PyTorch CUDA framework integrating: (i) a four-type variable space with a Mercer-PSD three-scale mixed kernel under dimension-scaled LogNormal priors (DSP-MixedGP) and an automatic Bayesian Factorization Machine (BFM-QUBO) branch for D_disc >= 100; (ii) parallel dual-space (Euclidean + Hamming) trust regions; (iii) two-stage decoupled acquisition pairing normalized Augmented Tchebycheff batch QUBO solving with GPU projected Adam continuous refinement, feasibility repair, and exact qLogNEHVI/qLogNParEGO screening with Phase-I recovery; and (iv) a ComputeRouter spanning CPU small-sample GP fitting (N <= 128), GPU Exact Enumeration (n <= 16), CUDA Simulated Bifurcation (16 < n <= 4096), and VRAM-guarded QAOA/Sub-QUBO plugins. Across a B1-B9 suite (14 benchmarks, 8 seeds) on an NVIDIA GeForce RTX 3090, Q-MORBO-Mix passes 9/9 gates (0 crashes, 0% duplicates), outperforms BoTorch on 4D ZDT1/ZDT2 (+5.0%/+9.1%) and ctGP on 5D mixed design (+3.7%), boosts HV by +46.1% (200D) and +21.3% (80D 4M mixed), cuts evaluations by 61.9% vs random search (ratio 0.381), and delivers up to 21.3x GPU-SB speedup (0.00% median gap to exact/best-found; up to 2.13% over CPU-SA) within 24.0 MB default B1-B9 peak VRAM (1316 MB / 1.29 GiB under 8192-cand. stress).

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26494) | 2026-12-17
