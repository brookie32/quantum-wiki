---
title: "What Do Foundation Potentials Know About XANES and EXAFS?"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.32636"
summary: "arXiv:2612.32636v1 Announce Type: cross Abstract: Foundation interatomic potentials are becoming a unified representation of atomic structure, but what they capture remains unclear. X-ray absorption s"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32636v1 Announce Type: cross Abstract: Foundation interatomic potentials are becoming a unified representation of atomic structure, but what they capture remains unclear. X-ray absorption spectroscopy (XAS) can offer a direct test of what these models learn. The near-edge region (XANES) of XAS is sensitive to local chemical environment, while the extended fine structure (EXAFS) depends on precise interatomic geometry. In this study, we train one multilayer perceptron (MLP) per region to predict simulated K-edge XANES and EXAFS of eight transition metals from frozen features of three foundation potentials, neighbor distances around each absorber atom, and multiple-scattering paths. With these inputs, all MLPs outperform a graph neural network trained from scratch, reducing XANES errors by 10 to 15% and EXAFS errors by 19 to 22%. Ablation studies show that shell-averaged features describe local chemistry but not precise geometry, and EXAFS requires explicit distances and paths. Most of what the features add comes from the potentials' architecture rather than pretraining. Pretraining gives a 5 to 9% gain on XANES near the absorption edge and adds little to EXAFS. Finally, we demonstrate how the trained models can be used by recovering bond and lattice distortions in a hematite example.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.32636) | 2026-12-22
