---
title: "Quantum circuit compilation as learned control of atom world lines"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37364"
summary: "arXiv:2612.37364v1 Announce Type: new Abstract: On a reconfigurable neutral-atom array, compiling a quantum circuit amounts to weaving atom world lines to optimally realize prescribed entangling gates"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37364v1 Announce Type: new Abstract: On a reconfigurable neutral-atom array, compiling a quantum circuit amounts to weaving atom world lines to optimally realize prescribed entangling gates. The physical costs of transport errors and decoherence associated with a given weave are a functional of the full world-line schedule. Here we introduce the Neutral Atom Compiler Agent (NACA), a reinforcement-learning compiler that constructs complete, physically admissible atom-transport schedules. NACA plans out each physical transport stroke as a series of admissible moves on a fictitious clock, jointly choosing destinations and concurrent movements. Warm-started from heuristic demonstrations, it learns to improve schedules using a fidelity model parameterized from hardware demonstrations. We show that NACA achieves higher modeled fidelity than a routing-aware heuristic compiler on Shor-code state preparation, with a 23% gain at 81 qubits. We also highlight native three-qubit gate compilation, which yields a four-order-of-magnitude advantage over heuristics for ripple-carry adder circuits on 118 qubits. Beyond head-to-head advantages on specific circuits, NACA shows versatility through transfer. Specifically, frozen checkpoints from Shor-code training transfer to larger registers, other circuit families, and native three-qubit gates without further training. Beyond prefixed circuits, this transferability lets us apply NACA to different circuits preparing the 64-qubit GHZ state to reveal when the benefit of reducing circuit depth runs out. Together, these results establish learned transport scheduling as a tool for circuit-compiler co-design and as a setting for physical artificial intelligence (AI) in weaving atom world-line bundles based on physical reality determining admissible actions and their costs.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37364) | 2026-12-23
