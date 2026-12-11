---
title: "Physiological Parameter Recovery from Few-Qubit Quantum Encodings of Biosignals"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16002"
summary: "arXiv:2612.16002v1 Announce Type: cross Abstract: Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters "
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16002v1 Announce Type: cross Abstract: Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters can be recovered after this step. We compared five quantum encoders across voice, electrocardiography (ECG), photoplethysmography (PPG) and electroencephalography (EEG). Synthetic signals with 33 known generating parameters enabled recovery assessment. Separate analyses evaluated prediction changes on four clinical datasets. At 12 qubits, half-range product encoding kept 85% of raw-descriptor recovery for voice and at least 95% for ECG, PPG and EEG. Classical principal component analysis (PCA) matched to the product-state dimension bound lost at most 6%. Angle encoding after PCA kept 33--80%. Halving the rotation range raised mean recovery in all four signals. Moving qubits towards the vocal-tract register increased F1 and F3 recovery by 8% and 19% but reduced speed-quotient and return-phase recovery by 18% and 28% relative to equal allocation. These directions recurred on a separately generated 1,500-item test set. In angle-PCA with fixed inputs, adding controlled-Z (CZ) gates lowered mean recovery by 5--43% relative to no CZ under the standard readout. Adjusting the observables restored no-CZ scores. Half-range product encoding changed clinical breathiness and PPG age R^2 by -0.049 (95% paired interval [-0.080,-0.018]) and -0.064 ([-0.127,-0.007]), approximately 11% below raw scores. Angle-PCA lowered these scores by 79% and 85%. Encoder studies should report rotation range, qubit allocation and measured observables.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16002) | 2026-12-11
