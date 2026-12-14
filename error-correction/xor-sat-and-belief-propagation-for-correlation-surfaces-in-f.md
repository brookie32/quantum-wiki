---
title: "XOR-SAT and Belief Propagation for Correlation Surfaces in Fault-Tolerant Quantum Circuits"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17638"
summary: "arXiv:2612.17638v1 Announce Type: new Abstract: Fault-tolerant quantum computations built from surface-code lattice surgery are commonly specified as ZX-diagrams, whose logical correctness is certifie"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17638v1 Announce Type: new Abstract: Fault-tolerant quantum computations built from surface-code lattice surgery are commonly specified as ZX-diagrams, whose logical correctness is certified by correlation surfaces: sets of stabilizers that propagate logical Pauli operators from inputs to outputs. Computing these surfaces relies either on general SAT encodings or ad-hoc graph traversal. We show that correlation surfaces are solutions of an XOR-SAT instance, derived from a ZX-diagram by decomposing every spider into three-legged spiders with linear parity (``pairwise'') or equality (``all-or-none'') constraints. This formulation (i) is solvable in polynomial time by Gaussian elimination, (ii) detects local and non-local applications of the Hopf rule through unsatisfiability, and (iii) maps directly to a parity-check matrix, so that message-passing decoders such as belief-propagation (BP) and ordered statistics decoding (OSD) can be reused as correlation-surface compilers. Moreover, the SAT formulation can be used by MaxSAT solvers for compiling optimal (i.e. minimal size) correlation surfaces. We show that BP-OSD finds every existing surface and is more than two orders of magnitude faster than MaxSAT on large diagrams. Its surfaces are on average only 2--8% larger than the minimum, while the surfaces found by a SAT solver can be more than 1000 times larger. We run benchmarks on ZX diagrams with up to 10^5 spiders, and show that our method makes just-in-time compilation of large fault-tolerant circuits practical.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17638) | 2026-12-14
