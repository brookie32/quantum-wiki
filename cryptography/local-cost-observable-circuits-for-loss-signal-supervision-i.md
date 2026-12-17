---
title: "Local Cost Observable Circuits for Loss Signal Supervision in Quantum Siamese Networks"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25171"
summary: "arXiv:2612.25171v1 Announce Type: new Abstract: Quantum siamese networks provide a parameter-efficient way to learn pairwise similarity, but switch-multiplexed designs trained only with final global m"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25171v1 Announce Type: new Abstract: Quantum siamese networks provide a parameter-efficient way to learn pairwise similarity, but switch-multiplexed designs trained only with final global measurements can lose useful VQC-dependent signal or rely on post-quantum classical heads. We propose a local-cost-supervised quantum siamese architecture. The method introduces switch-controlled local observable blocks for intermediate quantum embeddings distance/overlap supervision and a weighted aggregation circuit that estimates a combined local-global cost term using a single circuit run. This would otherwise have required multiple circuit runs for each of the local cost terms as the state of the circuit collapses after each measurement for the local cost terms. On the BindingDB drug-protein interaction benchmark using the Gao/BridgeDPI split, our method improves unseen-protein generalization without a post-quantum classical head, achieving 89.99 ACC and 94.54 AUROC as compared to 87.71 ACC and 93.11 AUROC for the best Qiamese with post-quantum classical head baseline. We also conduct testing on the PneumoniaMNIST dataset and achieve best metrics of 86.80 ACC and 90.24 AUROC. The results suggest that local observable supervision can improve trainability and reduce dependence on classical post-processing in quantum siamese models.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25171) | 2026-12-17
