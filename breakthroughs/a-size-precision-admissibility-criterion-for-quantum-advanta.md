---
title: "A Size-precision Admissibility Criterion for Quantum Advantage in Quantum Linear Solvers"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.18831"
summary: "arXiv:2612.18831v1 Announce Type: new Abstract: Quantum advantage for linear solvers is usually argued from query complexity, but the decisive quantities lie elsewhere. The quantum cost factorizes int"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.18831v1 Announce Type: new Abstract: Quantum advantage for linear solvers is usually argued from query complexity, but the decisive quantities lie elsewhere. The quantum cost factorizes into shots, queries, and gates per query, and the shots, which read out the state, are not algorithmic. We prove that sampling D components to accuracy epsilon takes Omega(D_{rm eff}/(p_{rm succ} fepsilon^2)) repetitions, for post-selection probability p_{rm succ}, register share f and effective length D_{rm eff}le D; with the solver's inverse, the best known readout costs sqrt{D D_{rm eff}/(p_{rm succ} f)}/epsilon. Against the classical cost, this gives a two-stage criterion for advantage, necessary but not sufficient, usable before any algorithm exists: an exponent gate, then a constant-factor test, reduced to one number, the break-even price r^*, the classical operations a logical gate may cost, to set against hardware roadmaps. It originates in AC power flow, where our Carleman lift removes the per-iteration readout seen as the main obstacle. Power flow still fails, structurally: on grids of up to 9,241 buses, readout and data access grow at least as fast as the classical solve, and much faster with conditioning. The criterion discriminates: a claimed exponential speedup for elastic waves is at most polynomial and fails, while the coupled oscillators it builds on pass, as does a 3D Poisson functional with linear elements and closed-form source. As consistency checks, it reproduces and sharpens three published verdicts by other groups. For the disputed nitrogenase (FeMoco) benchmark, the price alone decides: r^*approx10^{10} per logical Toffoli lies between a gate's cost in qubit-cycles and in equivalent exascale operations, and, for a non-decaying initial-state overlap, we predict the quantum route beats an exascale machine at N=404 orbitals only if classical cost grows faster than N^7 to N^8.



## Related
- [[quantum-advantage-of-permutation-invariant-functions-in-comm|Quantum Advantage of Permutation-Invariant Functions in Communication Complexity]]
- [[experimentally-testable-quantum-advantage-in-shallow-circuit|Experimentally Testable Quantum Advantage in Shallow Circuits]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.18831) | 2026-12-14
