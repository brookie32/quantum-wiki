---
title: "Quantum algorithm for computing radiative opacities of hot dense plasmas"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.31491"
summary: "arXiv:2612.31491v1 Announce Type: new Abstract: Radiative opacity characterizes energy transport in high-energy-density matter, from the radiation drive of inertial confinement fusion and X-ray free-e"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.31491v1 Announce Type: new Abstract: Radiative opacity characterizes energy transport in high-energy-density matter, from the radiation drive of inertial confinement fusion and X-ray free-electron laser experiments to the solar interior near the base of the convection zone. However, discrepancies between measurements and models persist, most prominently for the iron and oxygen opacities measured at the Z facility of Sandia National Laboratories. Classical first-principles methods must average over the large number of contributing electronic configurations, which introduces errors that are difficult to control. We present an end-to-end fault-tolerant quantum algorithm to compute the frequency-resolved dipole strength, and subsequently the opacity, of hot dense plasmas in the linear-response limit. The quantum algorithm relies on the following innovations introduced in this work: a hybrid state-preparation algorithm efficiently loading a thermal reference configuration and a stencil block encoding of the dipole perturbation. Moreover, the dipole spectrum is estimated from the transition-frequency histogram rather than a time-series measurement of the Green's function, improving shot counts at finite temperature. Combining these innovations, we use PennyLane to estimate Toffoli and logical-qubit counts for calculating the opacity of iron and oxygen at the Z facility conditions.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.31491) | 2026-12-22
