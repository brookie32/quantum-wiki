---
title: "Multiplexed State Preparation by CORDIC Arithmetic for the Periodic Poisson Isometry"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.31398"
summary: "arXiv:2612.31398v1 Announce Type: new Abstract: In a quantum linear solver for a two-dimensional periodic Poisson problem on an N imes N mesh of bilinear elements, preconditioned by the Laplacian, the"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.31398v1 Announce Type: new Abstract: In a quantum linear solver for a two-dimensional periodic Poisson problem on an N imes N mesh of bilinear elements, preconditioned by the Laplacian, the preconditioned operator is block-encoded through a matrix mat V. Under the Fourier transform, mat V is block diagonal, with one unit vector of length 8 per wavenumber, given in closed form by trigonometric functions of the wavenumber. To block-encode mat V, we therefore need a multiplexed state preparation: a circuit that prepares this vector for all N^2 wavenumbers at once. In the two standard constructions of such a circuit, a multiplexor with 3N^2 rotations and a lookup in a quantum read-only memory (QROM) with O(Nsqrt b) Toffoli gates for b-bit angles, the angles are tabulated classically, and the cost grows with N. In this paper, we give a circuit that computes the vector from the bits of the wavenumber instead of from a table. The circuit works in fixed-point arithmetic, in which each real number is represented by an integer Z in a register and read as Z/2^F, so that the gate count depends only on the number F of fractional bits, which is chosen for the required accuracy. In Part 1, the entries of the vector are computed as such integers with CORDIC rotation mode, which needs only shifts and additions. In Part 2, these integers are converted into amplitudes with two CORDIC vectorings, whose decision bits control the rotations directly, so that no division, square root, or angle register is needed. At N = 32 and F = 32, the circuit uses 23{,}089 Toffoli gates and 65 controlled rotations, with a measured error of 9.0 imes 10^{-9}. In every case we simulate, the error is at most 6N,2^{-F}, and we prove that it is at most a constant times F N,2^{-F}.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.31398) | 2026-12-22
