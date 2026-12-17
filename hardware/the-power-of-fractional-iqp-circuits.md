---
title: "The power of fractional IQP circuits"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25409"
summary: "arXiv:2612.25409v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits are a well-understood family of non-universal quantum circuits built from commuting gates. While sa"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25409v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits are a well-understood family of non-universal quantum circuits built from commuting gates. While sampling from them is believed to be hard, their expectation values can be estimated efficiently classically, which enables applications such as generative modeling and the validation of devices. In this work, we study how a continuous generalization of the IQP circuit class affects its most important properties. Namely, we replace the simple Hadamard transform by its fractional counterpart, whose orders interpolate between trivial and ordinary IQP circuits, opening up a natural resource-theoretic perspective. We show that the hardness of computing output probabilities carries over to every fixed nonzero order, and that for circuits of Z and CZ gates, which are classically simulable at the IQP order, approximating output probabilities becomes #mathsf P-hard. Consequently, these circuits admit no efficient classical sampler with constant multiplicative error, unless the polynomial hierarchy collapses. Fractional orders also make the circuits strictly more expressive, a separation that persists for one- and two-qubit gates with any number of hidden qubits. This comes at a cost in classical estimation: at generic orders, the natural generalization of the IQP estimator for the Fourier coefficients of the output distribution requires a number of samples that grows exponentially with the support of the observable, and thus remains efficient only for observables of logarithmic support. Marginal probabilities, however, can be estimated as efficiently as for ordinary IQP circuits at every order, which gives polynomial-time classical estimates of the squared maximum mean discrepancy with a Gaussian kernel, and thereby enables the classical training of the associated generative models and the validation of imperfect devices.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25409) | 2026-12-17
