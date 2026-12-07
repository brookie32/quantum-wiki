---
title: "QuInt-Net: Learning Functions with Sharp Features Using Quantum Neural Networks"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2510.10501"
summary: "arXiv:2510.10501v2 Announce Type: replace Abstract: Monte Carlo methods are widely used in particle physics, but resolving narrow peaks and discontinuities can require many samples. We study how sampl"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2510.10501v2 Announce Type: replace Abstract: Monte Carlo methods are widely used in particle physics, but resolving narrow peaks and discontinuities can require many samples. We study how sampling and loss functions affect the Quantum Integration Network (QuInt-Net), which learns antiderivatives and computes definite integrals from endpoint values. On one-dimensional benchmarks, we compare uniform sampling, Gradient Sampling (GS), and Hamiltonian Monte Carlo with several loss functions. GS weights use finite differences between candidates in their original unsorted order, so the GS results describe this order-dependent procedure. We also study data re-uploading quantum neural networks (QNNs), quantum signal processing, and a DQC1-style circuit with a pure work register. The effects of sampling and loss depend on the benchmark and on whether bin-integral or wider-interval errors are used. On the Breit--Wigner benchmark, the uniform-sampling QNN trained with mean squared error gives smaller relative errors than plain Monte Carlo in three resonance windows at equal sample size. With the same number of trainable parameters, the QNN's lowest subinterval-integral error is about 22 and 2.6 times that of a multilayer perceptron on the Breit--Wigner and step-function benchmarks, but 3.4 times lower on the oscillatory benchmark. This motivates extending QuInt-Net to sharp-feature integration problems in high-energy physics.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2510.10501) | 2026-12-07
