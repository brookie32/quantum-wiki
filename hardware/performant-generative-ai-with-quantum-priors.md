---
title: "Performant Generative AI with Quantum Priors"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15807"
summary: "arXiv:2612.15807v1 Announce Type: new Abstract: Quantum systems can represent complex, multimodal probability distributions, making them promising candidates for use as priors in generative models. Am"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15807v1 Announce Type: new Abstract: Quantum systems can represent complex, multimodal probability distributions, making them promising candidates for use as priors in generative models. Among current quantum computing platforms, quantum annealing processors are particularly attractive for their large scale and demonstrated access to spin-glass distributions that are hard to reproduce classically. Here we use these distributions as a generative resource within an image autoencoder and demonstrate competitive performance. The priors are prepared over a wide range of annealing times on a 4096-qubit subgraph of an Advantage2 quantum annealer. Incorporating such a large-scale, non-Boltzmann prior into an advanced generative framework required several technical innovations, including Hamiltonian-informed bridges, distribution matching across mixed continuous and discrete spaces, and a projected discriminator. Our model achieves considerably lower Frechet Inception Distance (FID) than a Bernoulli-prior baseline and is competitive with the state-of-the-art across multiple image datasets. For the studied priors, performance is best at annealing times where coherent evolution dominates the generation of critical correlations, so the quantum prior behaves more like a Born machine than a Boltzmann machine. To explain this, we introduce the correlation capacity, a spectral measure of the structure and effective dimensionality of the correlations available for encoding information, and show that it captures the observed behavior of FID vs annealing time.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15807) | 2026-12-11
