---
title: "NASQ: Real-Time Noise-Aware Backend Orchestration for Quantum Cloud Computing with Automatic Circuit Partitioning"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17702"
summary: "arXiv:2612.17702v1 Announce Type: cross Abstract: With the multitude of cloud-accessible quantum hardware now available from a variety of providers, there is a scheduling problem that existing tools d"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17702v1 Announce Type: cross Abstract: With the multitude of cloud-accessible quantum hardware now available from a variety of providers, there is a scheduling problem that existing tools do not address: how can it be decided which backend to send a quantum circuit to, and what if the circuit is not small enough for any one of the backends? This thesis introduces an experimental research framework, NASQ, that addresses this problem by integrating three contributions: the Quantum Reliability Score (QRS), which scores each circuit for each backend based on gate fidelity, depth penalty, calibration freshness and topology mismatch; automatic circuit partitioning via wire cutting, which transparently partitions circuits that are too large for the backend and predicts infeasibility without committing resources; and provider-specific noise simulation using thermal relaxation and depolarising models built from live calibration data. NASQ is validated through 89 executions distributed across five days on ten benchmark circuits (up to 200 qubits) across IBM Quantum and AWS Braket backends, under three systematic scenarios. Wire cutting enables execution of circuits exceeding backend capacity for sparse-entanglement families (QAOA, quantum adder), while correctly predicting infeasibility for all-to-all entanglement circuits (QFT). Matrix Product State simulation reduces memory from terabytes to megabytes for 40-qubit circuits. Three failure modes, sampling overhead saturation, depth-induced decoherence collapse, and MPS bond dimension explosion, are documented, turning scalability limits into measurable findings. The results demonstrate that noise-aware, calibration-driven backend orchestration is technically feasible and practically beneficial for QCaaS environments.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17702) | 2026-12-14
