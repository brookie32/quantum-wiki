---
title: "Error-bounded adaptive quantum simulation of open quantum dynamics"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35373"
summary: "arXiv:2612.35373v1 Announce Type: new Abstract: In open-system simulations, local errors can relax or accumulate. So to what extent can a fixed local tolerance give long-time accuracy? Here, we establ"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35373v1 Announce Type: new Abstract: In open-system simulations, local errors can relax or accumulate. So to what extent can a fixed local tolerance give long-time accuracy? Here, we establish a time-uniform error bound for variational simulation of open-system dynamics. We further identify how the decay rates and non-orthogonality of Liouvillian modes determine this bound, and give conditions under which it extends to the full state. To exploit this result algorithmically, we use orthogonal matching pursuit to select Pauli rotations from the residual (the mismatch between the circuit's motion and the master equation) with only one joint refit per addition. The error rate and curvature capture the linear and quadratic contributions used to propose the time step. A quadratic interpolation between successive circuit outputs provides a check of the residual throughout each step. For a time-independent Liouvillian with a bounded propagator and trajectories starting from the same state, a fixed tolerance on the continuous residual bounds the long-time error in decaying modes uniformly in time, even when errors initially grow. We test our algorithm by simulating excitation energy transfer in the Fenna-Matthews-Olson complex. At matched step counts, adaptive time stepping substantially reduces the global error relative to fixed time stepping in both the doubled-register and mixed-state encodings.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35373) | 2026-12-22
