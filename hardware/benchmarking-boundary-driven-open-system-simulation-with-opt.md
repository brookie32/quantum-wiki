---
title: "Benchmarking Boundary-Driven Open-System Simulation with Optimized Circuits and Time Steps"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15922"
summary: "arXiv:2612.15922v1 Announce Type: new Abstract: Open quantum systems govern dissipation, relaxation, and nonequilibrium transport, making their simulations a key computational primitive in quantum com"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15922v1 Announce Type: new Abstract: Open quantum systems govern dissipation, relaxation, and nonequilibrium transport, making their simulations a key computational primitive in quantum computing. Although quantum processors avoid exponential classical density-matrix scaling by realizing dissipation via ancilla coupling and reset, practical steady-state preparation is limited by entangling-gate overhead, circuit depth, ancilla control routing, and statistical sampling costs. Here, we benchmark and optimize digital quantum circuits for preparing stationary populations and transport currents in boundary-driven open spin chains. Comparing coherent shared-label dilations, dynamic feed-forward circuits, and rate-weighted randomized dissipation, we show that sampling one compensated boundary jump per step yields an endpoint-local, N+2-qubit Lie-Trotter circuit with markedly lower two-qubit gate and reset overhead.To further compress circuit depth, we introduce an offline warped-cosine time-step schedule validated by exact covariance propagation, which pairs coarse initial steps for fast relaxation with fine final steps to suppress stationary bias-cutting step counts by over 80% (up to 85.6% at N=100) for non-equilibrium steady states and transferring effectively to interacting XXZ chains. Combining resource scaling through N=100 with ten-site IBM-Phoenix experiments, we demonstrate the trade-offs between per circuit compression, sampling overhead, and observable-dependent error mitigation.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15922) | 2026-12-11
