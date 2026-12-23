---
title: "Analytic Nuclear Gradients for RI-Doubles Connected Moments: Backward Differentiation, an Orbital Z-Vector, and Lanczos Projection"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.34584"
summary: "arXiv:2612.34584v1 Announce Type: new Abstract: Analytic nuclear gradients provide the forces needed to optimize molecular geometries. We derive and implement analytic nuclear gradients of the resolut"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34584v1 Announce Type: new Abstract: Analytic nuclear gradients provide the forces needed to optimize molecular geometries. We derive and implement analytic nuclear gradients of the resolution-of-the-identity doubles connected moments (RI-DCM) energy for molecular geometry optimization. The gradient includes the response of the auxiliary Coulomb metric and of the Hartree--Fock orbitals. For a fixed geometry and DCM order, backward differentiation yields the integral and orbital-energy adjoints required by all Cartesian components in one reverse pass through the doubles recursion, and a single orbital Z-vector solve accounts for the occupied--virtual orbital response. To reduce ill-conditioning of the moment system built from nearly linearly dependent power vectors at high orders, we project the doubles operator onto a fully reorthogonalized Lanczos basis of the same Krylov subspace. The gradient includes the nuclear-coordinate dependence of this basis, evaluated on smooth branches of fixed Krylov rank with a nonsingular projected operator. For one selected Cartesian component in each of eight molecules, the backward Lanczos gradient agrees with the independently differentiated forward gradient to the reported precision. The eight components with available central energy differences agree with the backward gradients within 4imes10^{-7} hartree/bohr in magnitude.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.34584) | 2026-12-22
