---
title: "Enhanced Distributed Variational Quantum Eigensolver for Large-Scale MaxCut Problem"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2512.22056"
summary: "arXiv:2512.22056v3 Announce Type: replace Abstract: Direct variational encodings of weighted MaxCut assign one qubit to each vertex, thereby limiting the graph sizes accessible to near-term quantum de"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2512.22056v3 Announce Type: replace Abstract: Direct variational encodings of weighted MaxCut assign one qubit to each vertex, thereby limiting the graph sizes accessible to near-term quantum devices. We present an enhanced distributed variational quantum eigensolver (EDVQE) for weighted MaxCut that augments blockwise variational optimization with an alternating classical-quantum refinement procedure. Starting from a DVQE solution, classical single-vertex search and parameterized quantum perturbations successively update the graph partition, with the full-graph objective evaluated through a block-product representation. Numerical simulations address instances with up to 1000 vertices using 10-qubit subcircuits, and an application to the human ABCA1 locus illustrates the formulation of read-based haplotype phasing within this framework. To examine the hardware implementation of the refinement procedure, we realize a shallow, fixed-angle single-pair perturbation on SpinQ Shaowei CFC25 superconducting processor and incorporate the measured candidates into successive search rounds. The decoded candidates agree with the noiseless modes throughout 60 feedback rounds, while the accepted cuts coincide with those of a matched classical two-flip control. These results demonstrate the integration of limited-width quantum circuits into large-graph optimization and support the use of measurement-derived candidates in iterative hybrid search.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2512.22056) | 2026-12-11
