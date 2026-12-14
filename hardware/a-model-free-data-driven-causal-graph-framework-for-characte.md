---
title: "A Model-Free, Data-Driven Causal Graph Framework for Characterization and Calibration of Superconducting Quantum Chips"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.18517"
summary: "arXiv:2612.18517v1 Announce Type: new Abstract: As superconducting quantum processors scale, calibration becomes a critical bottleneck, characterized by high-dimensional parameter spaces, inter-qubit "
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.18517v1 Announce Type: new Abstract: As superconducting quantum processors scale, calibration becomes a critical bottleneck, characterized by high-dimensional parameter spaces, inter-qubit crosstalk, and non-stationary noise. Conventional model-based approaches often struggle to capture these complexities, while black-box optimization lacks interpretability. In this work, we propose a model-free, causality-aware framework that treats the system's underlying dependency structure as an explicit inference target for characterization and calibration. We construct interpretable layered dependency graphs by screening candidate edges with numerical independence tests and orienting retained edges according to the calibration sequence. Through numerical experiments on flux-to-frequency mapping and pulse-level tuning, we show that endpoint-conditioned flux scores rank residual coupling strengths under independent flux sampling. The pulse graphs show how responses spread across qubits and identify candidate performance metrics to remeasure after a control change. Given the inferred graphs, grouping perturbations reduces the optimization queries needed to reach a prescribed mean single-qubit Haar fidelity in the uncoupled and segmented-chain simulations of noiseless two-level qubits, even though the chain graph misses some affected targets in the recheck benchmark. These results support the framework as a diagnostic for calibration complexity and a data-driven description of effective connectivity, providing a systematic basis for modular system characterization.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.18517) | 2026-12-14
