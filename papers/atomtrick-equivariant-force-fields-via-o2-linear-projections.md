---
title: "ATOMTRICK: Equivariant Force Fields via O(2)-Linear Projections"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15579"
summary: "arXiv:2612.15579v1 Announce Type: cross Abstract: Equivariant machine learning force fields represent each atom by spherical tensor features, and their central design question is how one atom's featur"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15579v1 Announce Type: cross Abstract: Equivariant machine learning force fields represent each atom by spherical tensor features, and their central design question is how one atom's features should influence another's. The standard Clebsch-Gordan (CG) tensor product couples tensors that share an origin, whereas an interatomic message combines features expanded about different atoms, so the product guarantees equivariance but gives the message no physical meaning. We instead read a hidden state, as in SOAP and ACE, as the expansion of a function describing the atom's environment. An interatomic interaction then has two parts: a change of origin that re-expresses the sender's function about the receiver, and a map that extracts the sender's influence from it. The change of origin is an O(2)-equivariant linear map about the bond axis, and the second part must share this symmetry, which is stricter than the edge-aligned SO(2) layers of existing models. Building on this symmetry, we design ATOMTRICK, a CG-free equivariant transformer whose keys and values are learned, radially gated O(2)-linear projections in the bond frame, with provable O(3) equivariance. ATOMTRICK matches or improves on strong equivariant baselines on rMD17, MD22 and SPICE, is faster than the equivariant transformers it is compared with in nearly every setting, and runs stable nanosecond molecular dynamics.



## Related
- [[a-single-design-choice-determines-whether-machine-learning-m|A single design choice determines whether machine learning models of materials make physically impossible predictions]]
- [[variational-quantum-circuit-parameterization-of-schnet-a-sim|Variational Quantum Circuit Parameterization of SchNet: A Simulator-Based Feasibility Study for Conservative Molecular Force Fields]]
- [[a-hybrid-message-passing-and-electric-field-representation-f|A Hybrid Message-Passing and Electric-Field Representation for Electrostatic QM/MM Embedding with Machine Learning Interatomic Potentials]]
- [[physics-aligned-electronic-ground-state-learning-improves-ge|Physics-Aligned Electronic Ground-State Learning Improves Generalization]]
- [[a-nuclear-quantum-corrected-machine-learning-potential-revea|A nuclear-quantum-corrected machine-learning potential reveals quantum-enhanced hydrogen segregation at general grain boundaries in alpha-iron]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15579) | 2026-12-11
