---
title: "POQitA: A Scalable Parallel Branch-and-Bound for SWAP-Optimal Qubit Mapping"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15860"
summary: "arXiv:2612.15860v1 Announce Type: cross Abstract: Limited connectivity in Noisy Intermediate-Scale Quantum (NISQ) processors requires inserting SWAP gates to make two-qubit interactions executable. Th"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15860v1 Announce Type: cross Abstract: Limited connectivity in Noisy Intermediate-Scale Quantum (NISQ) processors requires inserting SWAP gates to make two-qubit interactions executable. These additional gates increase exposure to errors, making SWAP minimization important for circuit reliability. Yet exact Qubit Mapping (QM) remains computationally demanding, with Satisfiability (SAT)-based solvers outperforming earlier Branch-and-Bound (B&B) approaches. This paper introduces POQitA, a parallel B&B solver for minimum-SWAP QM that combines problem-specific branching, bounding, and fathoming with asynchronous parallel search. Its novel head-tail bound pairs assignment-dependent distance estimates with lower bounds on downstream subcircuits, precomputed and progressively strengthened by a tail-oracle ladder. The parallel architecture exploits receiver-initiated work stealing, private transposition tables, and parallel tail-oracle construction across up to 256 cores. Experiments on 48 instances covering twelve circuit families and two NISQ devices show that POQitA certifies 67% of instances on one core, compared with 52% for a state-of-the-art SAT-based exact solver under the same per-instance wall-clock budget. The certification rate rises to 81% with 16 processes and 85% with 256 processes, including 19 optimality certificates not obtained by either competing exact solver within that budget. On two challenging instances, strong-scaling experiments yield superlinear search-phase speedups of 616x and 862x at 256 processes, driven by reduced search work. Coordination overhead remains below 1% of total process-time. These results show that specialized B&B can outperform SAT-based solvers for exact QM even sequentially, while high-performance parallelization further extends the reach of optimality certification.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15860) | 2026-12-11
