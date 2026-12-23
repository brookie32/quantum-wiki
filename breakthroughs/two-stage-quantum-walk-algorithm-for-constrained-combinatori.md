---
title: "Two-Stage Quantum-Walk Algorithm for Constrained Combinatorial Optimization: Protein Folding on a Tetrahedral Lattice"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34632"
summary: "arXiv:2612.34632v1 Announce Type: new Abstract: The exponential growth of the conformational search space makes protein structure prediction a promising candidate for quantum advantage. However, quant"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34632v1 Announce Type: new Abstract: The exponential growth of the conformational search space makes protein structure prediction a promising candidate for quantum advantage. However, quantum optimisation of lattice protein models faces two challenges: (1) the fraction of self-avoiding conformations shrinks rapidly with chain length, falling below 5% at 13 residues on the tetrahedral lattice, and (2) standard mixing operators ignore the self-avoidance constraint, therefore spreading probability across infeasible conformations. We propose a novel anchored quantum walk optimisation algorithm (AQWOA), a two-stage framework that separates feasible-state preparation from energy optimisation. In the first stage, the original quantum walk optimisation algorithm (QWOA) prepares a sequence-independent anchor state concentrated on self-avoiding conformations, reaching total feasible probabilities of at least 98.8% for chains of 5-13 residues. In the second stage, this anchor state serves both as a warm start and as the basis of a novel anchor mixer that keeps the search largely within the feasible subspace. Across 300 sequences of 6-11 residues, AQWOA keeps the mean feasible probability above 91% and, at 11 residues, raises the mean ground-state probability from 0.02% to 17.5% relative to standard QWOA, a gain that neither component achieves alone. AQWOA provides a general framework for quantum optimisation of constrained combinatorial problems.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34632) | 2026-12-22
