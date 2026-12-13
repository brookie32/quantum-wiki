---
title: "Conditional Parameter Recovery of tanh Recurrent Networks from Fixed-Length Scalar Queries"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3340"
summary: "In a recurrent network, each hidden unit adds the contribution of the previous state to a constant bias. We give two finite constructions that separate the recurrent weights from this bias in anh netw"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

In a recurrent network, each hidden unit adds the contribution of the previous state to a constant bias. We give two finite constructions that separate the recurrent weights from this bias in anh networks using only the final scalar output of each sequence. We assume a known architecture, freely chosen real input sequences of fixed length Tge 2, zero initial states and exact arithmetic. For one layer of width m, we apply a three-point identity to outputs and then to offsets measured across histories. Given an exact input matrix of full row rank and assuming every readout weight is nonzero, we recover any recurrent matrix, the state bias and the affine readout in at most (2m+1)^2 queries. For scalar input and two layers of one unit each, we assume exact knowledge of the nonzero input, interlayer and readout weights and of the readout bias. At most 18 queries then recover both recurrent weights and both state biases. Neither bound includes estimating the supplied parameters. With all eight parameters unknown, direct fitting of output values followed by recurrent reconstruction used 210 queries per run, including checks. On 40 synthetic two-layer networks with FP32 targets and FP64 reconstruction, the maximum aligned parameter error was 4.73dot10^{-6} and the maximum held-out output error was 3.80dot10^{-6}. Joint fitting gave smaller maxima at the same budget.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3340) | 2026-12-12
