---
title: "Quantum Epistasis Model: Learning Higher-Order Protein Fitness Dependencies from Pairwise Quantum Interactions"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34612"
summary: "arXiv:2612.34612v1 Announce Type: new Abstract: Reconstructing protein fitness landscapes from limited experimental measurements is challenging due to the combinatorial growth of genotype space and hi"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34612v1 Announce Type: new Abstract: Reconstructing protein fitness landscapes from limited experimental measurements is challenging due to the combinatorial growth of genotype space and higher-order epistatic interactions. Walsh expansions provide an established framework for modeling these dependencies, but explicitly incorporating higher-order interactions increases the number of candidate features. We introduce the Quantum Epistasis Model (QEM), a supervised variational quantum framework that represents genotype-to-fitness relationships through computational-basis probabilities. QEM combines a parameterized epistatic phase Hamiltonian with continuous-time quantum-walk evolution on the genotype hypercube, allowing nonlinear fitness dependencies to emerge from pairwise phase interactions. Using progressive layerwise optimization, we evaluate QEM on the experimentally characterized mTagBFP2-mKate2 landscape of 2^{13}=8192 genotypes. QEM achieves a test R^2 of 0.9384 using 106 variational parameters, outperforming pairwise Walsh regression and achieving accuracy comparable to third-order Walsh models. The nonlinear MoCHI benchmark achieves higher predictive accuracy with more parameters in the investigated pairwise configuration. Progressive layerwise optimization achieves approximately 26-fold lower training mean squared error than direct full-circuit optimization at depth L=15 in the investigated comparison. Walsh spectral analysis reveals higher-order components in the learned fitness representation despite the pairwise phase Hamiltonian. Removing these components increases test RMSE by 43.7%, demonstrating their contribution to predictive accuracy. These findings establish QEM as a structured quantum approach to epistatic fitness prediction, capable of generating useful higher-order dependencies without explicitly parameterizing higher-order phase interactions.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34612) | 2026-12-22
