---
title: "Efficient classical training of bosonic Born machines beyond binary outputs"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16784"
summary: "arXiv:2612.16784v1 Announce Type: new Abstract: Born machines are quantum generative models that learn to produce samples resembling a given dataset. Their appeal stems from near-term protocols, such "
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16784v1 Announce Type: new Abstract: Born machines are quantum generative models that learn to produce samples resembling a given dataset. Their appeal stems from near-term protocols, such as Boson Sampling and its variants, which generate samples believed to be hard to produce classically. Training Born machines on realistic quantum hardware, however, requires costly measurements to estimate the loss function and its gradients. For certain models and loss functions, training can instead be performed entirely on a classical computer, reserving quantum hardware for sampling from the trained model. Existing approaches have largely focused on binary outcomes or collision-free output regimes. In this work, we overcome these restrictions by exploiting the spectral representation of the maximum mean discrepancy, which expresses the loss in terms of the characteristic functions of the target and model distributions. This formulation accommodates integer-valued data and allows both the kernel and the underlying group structure to be chosen according to the properties of the data. For bosonic models with photon-number-resolving measurements, these characteristic functions correspond to expectation values of phase-shifter operators, which admit efficient classical estimation for Boson Sampling and displaced Gaussian Boson Sampling, even with output collisions. We demonstrate our framework on synthetic and real-world datasets using models with up to 1,024 modes and 6,297,600 parameters. Our results suggest that retaining non-binary outcomes can reduce the required number of modes without compromising training performance.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16784) | 2026-12-11
