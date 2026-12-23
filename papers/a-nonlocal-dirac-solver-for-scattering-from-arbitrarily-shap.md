---
title: "A Nonlocal Dirac Solver for Scattering from Arbitrarily Shaped Graphene Nanostructures"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34749"
summary: "arXiv:2612.34749v1 Announce Type: cross Abstract: Graphene nanostructures are promising building blocks for terahertz and infrared antennas and scatterers. At the nanometer scale, however, their elect"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34749v1 Announce Type: cross Abstract: Graphene nanostructures are promising building blocks for terahertz and infrared antennas and scatterers. At the nanometer scale, however, their electromagnetic response depends on spatial dispersion and on the atomic termination of their edges, neither of which is captured by local surface-conductivity models. Existing methods that include these effects rely either on atomistic tight-binding calculations, whose cost grows unfavorably with size, or on continuum Dirac models restricted to specific geometries such as disks. This paper presents an approach for solving the coupled Dirac--Maxwell equations for graphene nanostructures of arbitrary shape. The approach is based on an end-to-end continuum solver that is fully nonlocal and accounts for both edge termination and geometry. The Dirac eigenmodes of the terminated sheet are computed from a boundary integral equation using the method of moments (MoM), combined with a contour-integral eigenvalue search and a procedure for rejecting spurious modes. These modes define a nonlocal current response to an electric field, which is inserted into an electromagnetic integral equation for the scattered vector potential. This equation is also solved with a MoM discretization that regularizes the singular kernels. The discretization of both the Dirac and Maxwell components is decoupled from the atomic lattice, so that its resolution is a numerical parameter and is not tied to the atomic scale. The solver is validated against an existing Dirac formulation based on the random-phase approximation and is demonstrated on a bridged dimer, whose near field changes with the chemical potential in a way that a local conductivity model cannot capture.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34749) | 2026-12-22
