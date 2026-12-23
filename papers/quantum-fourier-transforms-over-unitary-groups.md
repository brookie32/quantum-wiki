---
title: "Quantum Fourier Transforms over Unitary Groups"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37677"
summary: "arXiv:2612.37677v1 Announce Type: new Abstract: Efficient implementations of the quantum Fourier transform are known almost exclusively for finite or abelian groups, yet most fundamental symmetry grou"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37677v1 Announce Type: new Abstract: Efficient implementations of the quantum Fourier transform are known almost exclusively for finite or abelian groups, yet most fundamental symmetry groups of physics, such as SU(2) and SO(3), are neither. In this work, we construct efficient quantum Fourier transforms over all unitary groups U(d) and SU(d). On the irreducible representations whose highest weights have entries bounded by a bandlimit B, our circuits implement the transform up to error arepsilon with poly(d,log B,log(1/arepsilon)) gates. Our construction is based on an efficient quantum Howe transform, which generalizes the Schur transform from qudits to bosonic modes. Building on the structure theory of Lie groups, we further extend our techniques to every compact Lie group, including the orthogonal, symplectic, and exceptional groups. As consequences, we obtain efficient circuits for Clebsch-Gordan transforms with symmetric powers, for the Jacobi, Hahn and Racah transforms with real parameters, and for spherical harmonic transforms in every dimension. We give two main applications. First, we generalize phase estimation from U(1) to all unitary groups, and use it to obtain an efficient algorithm that learns an unknown unitary or isometry from a number of queries that is optimal in all parameters. Second, we use the transform to switch between the electric and the magnetic basis of a lattice gauge theory. This gives a simulation of SU(N) gauge theories for all N, at a cost that is polynomial in N and in the logarithm of the electric cutoff. Finally, we discuss the hidden subgroup problem over SU(2).

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37677) | 2026-12-23
