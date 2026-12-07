---
title: "Quantum machine learning for breast imaging: comparative benchmarks and resource estimates for amplitude encoding"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.06503"
summary: "arXiv:2612.06503v1 Announce Type: cross Abstract: Objective: Quantum machine learning is a promising route to better generalisation from the limited labelled data typical of breast imaging. We compare"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.06503v1 Announce Type: cross Abstract: Objective: Quantum machine learning is a promising route to better generalisation from the limited labelled data typical of breast imaging. We compare variational quantum models with matched classical models on clinical breast-imaging tasks and quantify the circuit resources that amplitude encoding of mammograms requires. Approach: Variational quantum and matched classical heads were compared on three tasks, with every quantum model evaluated by exact classical statevector simulation: BI-RADS assessment on CBIS-DDSM (two seeds, exploratory), multimodal malignancy classification on RSNA-2023 (20 paired seeds) and a matched-budget replication on BreastMNIST. Amplitude-encoding circuits were transpiled to a superconducting backend model at five image sizes up to 32x32 pixels, and the fitted depth law was extrapolated to clinical resolutions. Main results: A hybrid quantum head matched a ResNet50 head on quadratic weighted kappa (+0.015) and trailed on macro-AUROC (-0.016); a variational fusion head showed no significant difference from a parameter-matched classical head (DeltaAUROC -0.0063 [-0.0132, +0.0006]); and in a matched-budget replication of a published 57-parameter quantum convolutional network, a 50-parameter classical control was ahead at every training size. Ordinal decoders roughly halved the generalisation gap of both heads. Transpiled depth grew by about 8.3 per pixel, which places mammographic resolutions 136 to 5,655 times beyond an executable depth of 10^4. Significance: Input encoding is the key design challenge for quantum models in mammography. Encodings of low-dimensional representations, evaluated against matched classical baselines, are a promising direction for clinical quantum machine learning.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.06503) | 2026-12-07
