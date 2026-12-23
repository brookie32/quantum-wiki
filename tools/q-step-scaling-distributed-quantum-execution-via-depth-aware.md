---
title: "Q-STEP: Scaling Distributed Quantum Execution via Depth-Aware Workload Decomposition"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "tools"
tags: [tools, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37233"
summary: "arXiv:2612.37233v1 Announce Type: new Abstract: Distributed quantum computing (DQC) can execute circuits beyond the operating envelope of a single quantum processor. Circuit cutting supports this mode"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37233v1 Announce Type: new Abstract: Distributed quantum computing (DQC) can execute circuits beyond the operating envelope of a single quantum processor. Circuit cutting supports this model by decomposing circuits for independent execution and classical reconstruction, but exponential sampling overhead and cut-minimization objectives that ignore execution constraints limit its utility. We propose Q-STEP (Quantum Scaling Technique for Execution-aware Partitioning), which jointly optimizes cut placement, hardware feasibility, and workload orchestration for heterogeneous cloud QPUs. Q-STEP minimizes a system-level execution surrogate that combines partition-specific sampling cost, subcircuit depth, and fixed job overhead. It integrates a hierarchical coarsening--refinement engine, a coupled width--depth feasibility model calibrated using IBM Quantum measurements, and an in-the-loop load-balancing scheduler. Across eight benchmark families, Q-STEP achieves sub-second optimization in 75% of evaluated cases and an average 66.9imes speedup, with peaks up to 276imes, over Qiskit Addon Cutting (QAC). In multi-worker settings, Q-STEP reduces modeled execution overhead by an average of 8.59imes over heterogeneity-blind partitioning on heterogeneous pools and by a median of 4.3imes over FitCut on homogeneous pools. In the single-worker setting, it attains the lowest modeled overhead in 59.4% of instances against QAC, FitCut and CutQC. A GHZ-80 case study on ibm_fez evaluates an uncut reference and four independently produced plans through QPU execution and reconstruction. In one selected execution per method, Q-STEP achieves the highest observed mean pairwise correlation (0.479) and the lowest measured pipeline time among the cut workloads (9.7 s).

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37233) | 2026-12-23
