---
title: "Invertibility and the variational bound in neural canonical transformations for fermions at finite temperature"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35727"
summary: "arXiv:2612.35727v1 Announce Type: new Abstract: We study invertibility in neural canonical transformations, which apply a learned coordinate map to orthonormal base states to model interacting fermion"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35727v1 Announce Type: new Abstract: We study invertibility in neural canonical transformations, which apply a learned coordinate map to orthonormal base states to model interacting fermions at finite temperature. An invertible map keeps the transformed states orthonormal, which guarantees that the ensemble free energy is an upper bound on the exact value. Continuous normalizing flows (CNFs) are invertible by construction but require solving an ordinary differential equation; unconstrained residual networks avoid this cost but are not invertible in general. We show that the bound is no longer guaranteed once such a network develops a fold, where its Jacobian determinant changes sign. Past a generic fold, the ensemble free energy and the variance of its Monte Carlo estimate are infinite; if the free energy remains finite, we bound how far it can fall below the exact value. We observe that training drives the network toward folds, as its Jacobian determinant shrinks to build the Coulomb hole. For two electrons, we construct an invertible pair map with two parameters that provides the hole directly. In a two-dimensional harmonic trap, residual networks fold at strong coupling for two electrons and at every coupling tested for four electrons. When composed with the pair map, the network stays well away from a fold; at the strongest coupling, the error in the free energy falls by about a quarter, and the variance of its estimate by a factor of over 100. With the pair map, a CNF can also replace the residual network with matching accuracy and a guaranteed bound.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35727) | 2026-12-23
