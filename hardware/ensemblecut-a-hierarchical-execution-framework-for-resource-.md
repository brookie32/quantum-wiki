---
title: "EnsembleCut: A Hierarchical Execution Framework for Resource-Constrained Heterogeneous Quantum Ensembles"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16842"
summary: "arXiv:2612.16842v1 Announce Type: new Abstract: Near-term noisy intermediate-scale quantum (NISQ) processors are constrained by limited qubit capacity, connectivity, and coherence, preventing the exec"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16842v1 Announce Type: new Abstract: Near-term noisy intermediate-scale quantum (NISQ) processors are constrained by limited qubit capacity, connectivity, and coherence, preventing the execution of large quantum neural networks (QNNs) on a single device. Meanwhile, chiplet-based quantum architectures are becoming practical, as exemplified by Rigetti's modular multi-chip quantum processors. This work presents EnsembleCut, a hierarchical execution framework for heterogeneous multi-chiplet quantum systems that combines ensemble learning, intra-model circuit cutting, and pipelined execution to scale QNN inference beyond the resource limits of individual quantum processors. The proposed framework maps each ensemble model to a dedicated quantum chiplet, partitions each model into resource-compliant subcircuits, and executes them through a pipelined workflow that improves throughput while preserving prediction accuracy. Experimental evaluation on the MNIST, Fashion-MNIST, and Digits (typical benchmarks for QNNs) using ideal simulation, hardware-calibrated IBM noisy backends, and real IBM Quantum hardware demonstrates that EnsembleCut executes larger logical QNNs under strict qubit constraints, achieves up to 8% higher classification accuracy, and achieves up to 8.9x speedup improvement over conventional sequential execution under our hardware-calibrated analytical timing model. These results demonstrate the feasibility and competitive performance of combining heterogeneous quantum resources, intra-model circuit cutting, and ensemble execution, motivating future system design research on distributed quantum system execution and resource partitioning.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16842) | 2026-12-11
