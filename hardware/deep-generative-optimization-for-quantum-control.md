---
title: "Deep Generative Optimization for Quantum Control"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17961"
summary: "arXiv:2612.17961v1 Announce Type: new Abstract: High-fidelity qubit control requires optimizing control pulses in a high-dimensional waveform space. Conventional methods, such as a gradient-free dress"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17961v1 Announce Type: new Abstract: High-fidelity qubit control requires optimizing control pulses in a high-dimensional waveform space. Conventional methods, such as a gradient-free dressed chopped random basis (dCRAB) method, restrict waveforms to a linear combination of a limited set of basis functions, limiting expressivity and requiring many costly evaluations. We propose a deep generative optimization protocol using a variational autoencoder (VAE) that compresses 500-dimensional pulse waveforms into an 8-dimensional latent vector. The trained VAE decoder serves as an expressive waveform generator, enabling direct optimization in the low-dimensional latent space without relying on any predefined basis. Because the number of optimization variables is reduced, a direct-search optimizer can find high-fidelity pulses with fewer cost-function evaluations than conventional methods. Applied to a spin qubit under Ornstein--Uhlenbeck noise, our method reduces the average infidelity from 1.2% (best dCRAB waveform) to 0.9% at a noise correlation time of 100 us, a 25% reduction. Consistent improvement is observed across correlation times from 100 us to 0.01 us. Our approach is platform-agnostic and readily extensible to other qubit platforms, providing a scalable path to high-performance quantum control.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17961) | 2026-12-14
