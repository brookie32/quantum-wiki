---
title: "Spectral Recovery Learning for Measurement-Free Quantum Error Correction"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07634"
summary: "arXiv:2612.07634v1 Announce Type: new Abstract: We introduce Spectral Recovery Learning (SRL), a framework for measurement-free quantum error correction (QEC) using quantum autoencoders (QAEs). Instea"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07634v1 Announce Type: new Abstract: We introduce Spectral Recovery Learning (SRL), a framework for measurement-free quantum error correction (QEC) using quantum autoencoders (QAEs). Instead of viewing QEC as a state-recovery problem, SRL reframes it in the Pauli transfer matrix (PTM) representation, where noise attenuates and redistributes information across Pauli modes; recovery then becomes spectral reconstruction -- filtering and mixing noisy modes to restore the noise-free spectrum. This perspective motivates a parameterized-quantum-circuit (PQC)-based QAE architecture for efficient Pauli-mode mixing, together with a spectral loss function that directly targets code-space restoration and logical-information preservation rather than global fidelity. The resulting loss is predominantly local, dominated by stabilizer observables, and requires only three fixed measurement settings for CSS codes, yielding a markedly more favorable optimization landscape than global fidelity objectives. Across repetition, perfect, Steane, and LNCY codes, SRL matches or exceeds conventional QEC under diverse noise models, including correlated dephasing, amplitude damping, and combined noise processes, and generalizes across error rates without retraining. We further derive a closed-form break-even error rate quantifying SRL's advantage under realistic gate noise, and validate the approach on an IBM Heron r3 device, where the offline-trained recovery outperforms a syndrome-based QEC implementation for the longer storage times sampled.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07634) | 2026-12-07
