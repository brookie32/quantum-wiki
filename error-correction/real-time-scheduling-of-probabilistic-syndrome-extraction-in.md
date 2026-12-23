---
title: "Real-time scheduling of probabilistic syndrome extraction in maximally-modular quantum networks"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35472"
summary: "arXiv:2612.35472v1 Announce Type: new Abstract: Maximally-modular quantum architectures, in which each module hosts a minimal number of physical qubits, are a promising route towards scalable fault-to"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35472v1 Announce Type: new Abstract: Maximally-modular quantum architectures, in which each module hosts a minimal number of physical qubits, are a promising route towards scalable fault-tolerant quantum computation, and naturally provide the non-local connectivity required by high-rate quantum low-density parity-check (qLDPC) codes. However, inter-module stabiliser measurements mediated by photons rely on probabilistic heralded entanglement generation, complicating the synchronisation of quantum error-correction (QEC) cycles. To address this, we introduce a multi-level framework for scheduling the syndrome extraction of qLDPC codes in such architectures. At the circuit level, we formulate the partitioning of stabiliser measurements into parallel executable subsets as a strong hypergraph-colouring problem. Within each subset, heralded entanglement-generation trials are parallelised subject to hardware constraints, and successfully generated Bell pairs are fused to perform Shor-style syndrome extraction. We then compare four heuristic strategies for deciding when to switch between subsets, ranging from fixed cut-off times to adaptive rules that use real-time information about previous yields and unsuccessful checks. We evaluate the framework for rotated surface, hyperbolic surface, and bivariate bicycle codes using a circuit-level noise model motivated by trapped-ion architectures based upon cavity-enhanced heralded entanglement generation. We find that the best strategy depends on how long the local operations used to measure each check take. When these operations are fast, measuring the same check several times within a subset is most strongly associated with higher logical error rates, whereas when they are slow, longer rounds are. These results inform the co-design of hardware, codes, and schedulers for distributed QEC.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35472) | 2026-12-22
