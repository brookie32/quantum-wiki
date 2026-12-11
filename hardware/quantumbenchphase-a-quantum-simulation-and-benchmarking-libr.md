---
title: "QuantumBenchPhase: A quantum simulation and benchmarking library for generating phase diagrams"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15933"
summary: "arXiv:2612.15933v1 Announce Type: new Abstract: Application-oriented quantum benchmarking increasingly centers on Hamiltonians rather than hardware metrics, but a Hamiltonian alone is not a benchmark:"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15933v1 Announce Type: new Abstract: Application-oriented quantum benchmarking increasingly centers on Hamiltonians rather than hardware metrics, but a Hamiltonian alone is not a benchmark: it must be mapped, swept across a parameter family, executed, and reduced to an observable. We argue that phase diagrams organize this workflow, asking whether a method reproduces the shape of an entire parameterized family, including any boundary where behavior changes, rather than a single circuit. We present QuantumBenchPhase (QBP), a modular open-source Python library that configures this workflow in one command. QBP provides built-in lattice models, the variational quantum eigensolver (VQE), iterative quantum phase estimation (IQPE), the density matrix renormalization group (DMRG), open and periodic boundaries, and parallel execution, and ingests any HamLib Hamiltonian. Its error mitigation (dynamical decoupling, zero-noise extrapolation, and M3 readout correction) shares a common interface, so new techniques plug in modularly. Because model, geometry, observable, method, backend, and mitigation are independent parameters of one specification, a single change isolates one variable, and quantum results are checked against classical or exact references. VQE reproduces the analytic Haldane energy landscape to a mean absolute error of 0.90 against DMRG's 0.011, and a noisy single-qubit band-structure run holds VQE's mean error to 0.013 against IQPE's 0.036. Hubbard spin structure factors recover paramagnetic, ferromagnetic, and antiferromagnetic phases, site densities separate hard-wall from soft-confinement boundaries, and on IQM Garnet our error mitigation cuts mean energy error from 2.08 to 0.79. HamLib's molecular hydrogen, transverse-field Ising, and 3-SAT Hamiltonians run through the same interface, resolving on hardware where a fixed 3-SAT instance family becomes unsatisfiable, to within 0.10 clauses.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15933) | 2026-12-11
