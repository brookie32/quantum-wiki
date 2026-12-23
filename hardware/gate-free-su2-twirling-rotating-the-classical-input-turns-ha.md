---
title: "Gate-free SU(2) twirling: rotating the classical input turns hardware noise in equivariant quantum circuits into depolarizing noise"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33086"
summary: "arXiv:2612.33086v1 Announce Type: new Abstract: Equivariant quantum circuits for three-dimensional data are built to respect rotations, but hardware noise singles out laboratory axes and breaks this s"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33086v1 Announce Type: new Abstract: Equivariant quantum circuits for three-dimensional data are built to respect rotations, but hardware noise singles out laboratory axes and breaks this symmetry, so a model trained in one orientation fails in another. The standard Pauli twirl does not help, because it leaves dephasing untouched and its random gates cannot be moved through the non-Clifford data rotations of an encoding. We show that for SU(2)-equivariant circuits a twirl over the full rotation group needs no additional gate. It suffices to rotate the classical input by a fresh random rotation in every shot, and equivariance carries this one rotation to every noise location in the circuit. Arbitrary local noise between the gates, including coherent, non-unital and anisotropic errors, then acts on average like depolarizing noise with the same average gate fidelity, up to a second-order error that we bound and show to be nonzero in general. The resulting noise model has one parameter per location, which randomized benchmarking provides, and estimating the twirled output needs no extra shots. For noise at the end of the circuit the twirled output follows from the ideal one to all orders. Two- and three-body rotation invariants are then only rescaled and shifted by constants, and for identical unital noise the distortion of a degree-k invariant is a scalar for every channel exactly when kin{2,3,5}. On an IQM superconducting processor, the input twirl suppresses the first-order response to an injected coherent error by at least a factor of 4.9 at 95% confidence, and the twirled outputs agree with a depolarizing prediction built from the device calibration alone. In simulations of rotation-invariant activity recognition from wearable inertial sensors with noise calibrated to IBM and IQM devices, the twirl restores the noiseless accuracy, also on dephasing-limited hardware where Pauli twirling recovers almost nothing.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33086) | 2026-12-22
