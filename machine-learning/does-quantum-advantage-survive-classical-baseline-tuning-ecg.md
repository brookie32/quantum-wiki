---
title: "Does Quantum Advantage Survive Classical Baseline Tuning? ECG and Collider Anomaly Detection"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35740"
summary: "arXiv:2612.35740v1 Announce Type: cross Abstract: Quantum kernels are sometimes reported to outperform classical methods, but some comparisons rely on untuned classical baselines or random data splits"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35740v1 Announce Type: cross Abstract: Quantum kernels are sometimes reported to outperform classical methods, but some comparisons rely on untuned classical baselines or random data splits. We test this claim on ECG and Collider anomaly detection. A convolutional autoencoder compresses each heartbeat into a latent vector, an eight-qubit feature map embeds it, and the resulting fidelity kernel is used in a one-class support vector machine trained on normal beats only. We use the MIT-BIH and PTB-XL databases with patient-disjoint training, validation and test sets. The hyperparameters of every detector are chosen on the validation patients, using their labelled anomalies. Following the default setting of the released code of Belis et al., the test patients are then scored once, after an earlier exploratory run, on a balanced sample of 720 events in five folds, for five repeats with different random-number-generator (RNG) seeds. On MIT-BIH the best quantum kernel reaches an AUC of 0.821 (95% CI 0.728 to 0.898). This is not distinguishable from the best-tuned classical kernel (difference-0.003, CI-0.038 to 0.034). We detect no effect of entangling gates on either dataset, although the intervals allow effects of up to about 0.05. On PTB-XL the quantum kernel beats an untuned RBF kernel by 0.083, but not a tuned one, and it stays below an RBF trained on all data (-0.050). On PTB-XL the apparent advantage therefore depends on how carefully the classical baseline is tuned. The reconstruction error of the autoencoder alone has the highest AUC on MIT-BIH (0.872). A reassessment of the original LHC benchmark reproduces its reported quantum-default-RBF gap, but finds that it does not persist in AUC against a validation-tuned classical RBF and Laplacian kernels in the examined settings.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35740) | 2026-12-23
