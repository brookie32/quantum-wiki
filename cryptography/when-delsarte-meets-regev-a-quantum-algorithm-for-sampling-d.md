---
title: "When Delsarte meets Regev: a quantum algorithm for sampling dual points from Homogeneous spaces"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3518"
summary: "Regev's quantum reduction has proved to be a fundamental quantum algorithm in cryptography, but also, more recently, in quantum computing. This reduction demonstrated that Learning With Errors (mathsf"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Regev's quantum reduction has proved to be a fundamental quantum algorithm in cryptography, but also, more recently, in quantum computing. This reduction demonstrated that Learning With Errors (mathsf{LWE}) is a problem particularly well-suited to cryptography by identifying its source of hardness and thereby providing strong guarantees regarding its difficulty. Regev's framework has also proved recently to be particularly useful in demonstrating algorithmic quantum advantages. We extend Regev's quantum reduction to a much more general context using objects from Delsarte's association scheme theory (tools originally useful for obtaining packing bounds), in particular Gelfand pairs and Fourier theory derived from homogeneous spaces via representation theory. We obtain a quantum reduction which identifies the Learning With Orbits (mathsf{LWO}) problem and its source of hardness. mathsf{LWO} is a problem parametrized by the choice of a group and a set on which it acts. We show how to make this choice in order to recover mathsf{LWE}, but also problems that, at first sight, appear unrelated, such as those involving in deciding whether two Euclidean lattices or two linear codes are isometric like mathsf{LIP}, as well as problems whose hardness is used as a security assumption in multivariate- and isogeny-based cryptography. Therefore our quantum reduction makes it possible to identify the source of hardness for the vast majority (if not all) of the problems used in quantum-safe cryptography. Another of our contributions is to show, via our reduction, how to use Sendrier's so-called support-splitting algorithm (which efficiently compute the underlying isometry between any two isometric binary linear codes) as well as the quantum Fourier transform over mathbf{GL}_{n}(F_2), to obtain in sub-exponential time a quantum sampler that would, in principle, require exponential time in the classical setting. This thus demonstrates how our approach can be used to achieve potential new algorithmic quantum advantages. These are preliminary results. Our quantum algorithm offers a huge degree of freedom: to be instantiated, it requires only a homogeneous space, that is, a group acting transitively on a set.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3518) | 2026-12-21
