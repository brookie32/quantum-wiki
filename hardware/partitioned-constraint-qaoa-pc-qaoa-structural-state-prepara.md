---
title: "Partitioned-Constraint QAOA (PC-QAOA): Structural State Preparation and Penalty Enforcement for Quantum Optimization"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2508.02590"
summary: "arXiv:2508.02590v3 Announce Type: replace Abstract: Constrained combinatorial optimization remains challenging for quantum algorithms because feasibility must be enforced through penalty terms or prob"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2508.02590v3 Announce Type: replace Abstract: Constrained combinatorial optimization remains challenging for quantum algorithms because feasibility must be enforced through penalty terms or problem-specific mixers. We introduce Partitioned-Constraint QAOA (PC-QAOA), which partitions constraints into those enforced structurally via feasible-state preparation and feasibility-preserving mixers, and those enforced energetically through penalties. Disjoint-support constraints can be prepared in parallel with small cumulative error when gadget errors are small. Cardinality, assignment, and flow conservation constraints admit efficient exact state preparation. We also give a general exact construction for weighted and quadratic constraints, practical for small supports. Across 500 instances spanning multiple constraint families, we compare PC-QAOA against a fully penalized baseline (PenaltyQAOA) and two fully structural baselines (QAOA+ and GM-QAOA). PC-QAOA substantially improves feasibility and solution quality relative to PenaltyQAOA with roughly 22 times higher average optimal-solution probability at five layers. At an equal number of layers, it requires substantially fewer gates and lower circuit depth than QAOA+ and GM-QAOA without ancilla qubits, an advantage that persists after routing onto linear and grid qubit connectivity. Using these gate savings for additional layers with variationally optimized angles, PC-QAOA gives higher average optimal-solution probability than the fully structural baselines, demonstrating the value of partial structural enforcement as a middle ground.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2508.02590) | 2026-12-22
