---
title: "FEED: free energy estimator for decoding qLDPC codes under circuit-level noise"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35012"
summary: "arXiv:2612.35012v1 Announce Type: new Abstract: Practical quantum error correction relies on efficient decoding, which infers the logical class of the faults from the observed syndrome. An optimal dec"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35012v1 Announce Type: new Abstract: Practical quantum error correction relies on efficient decoding, which infers the logical class of the faults from the observed syndrome. An optimal decoder sums the probabilities of exponentially many fault configurations in each class, which is prohibitively expensive. In the language of statistical mechanics, these configurations form an energy landscape for each class, and optimal decoding picks the class of lowest free energy. In this work, we introduce the free energy estimator for decoding (FEED), which extends existing decoders with an efficient estimate of these free energies. At practical physical error rates p of a few tenths of a percent, the statistical-mechanics model is at low temperature, since its effective temperature T_{eff} = 1/ln[(1-p)/p] is small compared with the energy of one fault. FEED exploits this to approximate the free energy of a class by the energy of its dominant saddle point, the lowest configuration, together with the entropy of its low-lying fluctuations. To reach the saddle point, we develop a greedy descent that lowers fault configurations to the bottoms of their energy valleys by local moves within the logical class. We then explore the low-lying configurations around the saddle point and sum over them to obtain the entropy. As a concrete application, we run FEED on the fault configurations proposed by belief propagation with ordered-statistics decoding (BP-OSD), restarted with perturbed priors, and obtain a practical decoder that we call perturbed BP-FEED. On the [[144,12,12]] and [[288,12,18]] bivariate bicycle codes under circuit-level noise, its logical error rate is lower than the best of BP-OSD, Relay-BP and Tesseract by a factor of 1.4 to more than ten, and it decodes faster than all three. On the [[144,12,12]] code, it also reaches a logical error rate 4.3 to 9.2 times lower than the neural decoder Cascade.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35012) | 2026-12-22
