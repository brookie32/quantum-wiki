---
title: "Pyhami: a Python package for differentiable rotational-vibrational Hamiltonians in arbitrary coordinates"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.34133"
summary: "arXiv:2612.34133v1 Announce Type: new Abstract: The variational optimization of molecule-specific vibrational coordinates and their use in downstream tasks require differentiable software for the cons"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34133v1 Announce Type: new Abstract: The variational optimization of molecule-specific vibrational coordinates and their use in downstream tasks require differentiable software for the construction of the underlying rotational-vibrational Hamiltonians. This is hindered by the fact that many existing potential energy surfaces and kinetic energy operators are implemented in programming languages with little support for automatic differentiation. The reuse of potential energy surfaces in new coordinates is further hindered by the lack of common standards for their distribution and for the definition of their coordinate systems. We present Pyhami, a Python package for the automated construction of differentiable rotational-vibrational Hamiltonians in arbitrary coordinates using JAX. The kinetic energy operator is constructed in a general form using the G-matrix formalism. The potential energy surfaces are implemented either as native Python functions or as wrappers around Fortran libraries. Foreign code is differentiated at the LLVM intermediate-representation level using the Enzyme automatic-differentiation tool. Each surface is distributed together with an explicit definition of its coordinate system and is maintained under version control and testing, which makes Pyhami a shared resource for the community. The implementation is available at https://github.com/robochimps/pyhami.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.34133) | 2026-12-22
