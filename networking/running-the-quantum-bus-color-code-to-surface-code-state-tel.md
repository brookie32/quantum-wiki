---
title: "Running the Quantum Bus: Color Code to Surface Code State Teleportation on a Superconducting Quantum Processor"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "networking"
tags: [networking, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33759"
summary: "arXiv:2612.33759v1 Announce Type: new Abstract: Mixed-code setups, such as using separate codes for storage and compute, provide a larger design space than single-code setups. We demonstrate logical s"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33759v1 Announce Type: new Abstract: Mixed-code setups, such as using separate codes for storage and compute, provide a larger design space than single-code setups. We demonstrate logical state teleportation at distance 3 between a color code and a surface code on IQM's 54-qubit square-lattice superconducting QPU Emerald. To account for resets performed via readout and classically controlled correction, as well as higher readout noise rates and slower speeds than other circuit components, we augment the merge measurements with distance d=2 repetition codes. We implement a neural network decoder that outputs soft information and show that post-selecting on decoder uncertainty improves logical error rates from 0.3459(33) (no post-selection) to 0.0494(48) with a 10% survival rate. We compare to Tesseract and a sliding-window lookup table decoder. Furthermore, we show how to adapt color-to-surface code lattice surgery to larger distances and to yoking of the surface code, accounting for the different boundary orientations between rotated surface code with canonical syndrome extraction and triangular color code with superdense syndrome extraction on a square lattice. We benchmark the full circuits in simulation, and also perform stability simulations of the merge steps. Finally, we explore using a simple effective logical error model to estimate the logical error rates of larger circuits. Effective models enable fast cost estimation for optimization and compilation, including for decisions on when to switch between codes.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33759) | 2026-12-22
