---
title: "QCeNN-Laya: Routing, Sampling, and Noise in Fixed Householder Circuits for Typed Decisions"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36062"
summary: "arXiv:2612.36062v1 Announce Type: new Abstract: A small quantum register can encode many labels, but register width alone reveals little about predictive accuracy or implementation cost. This study ev"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36062v1 Announce Type: new Abstract: A small quantum register can encode many labels, but register width alone reveals little about predictive accuracy or implementation cost. This study evaluates fixed Householder circuits for categorical, ordinal, and binary decisions. A classical procedure fits the reflection vectors, and a deterministic decoder pools all measurement outcomes. The analysis derives exact gate counts and identifies when zero-padding leaves every class probability unchanged. On 2,000 synthetic decisions, noiseless simulation yielded 72.85% accuracy at seven qubits and 72.75% at eight. The paired 95% interval for the difference ranged from -1.35 to 1.50 percentage points. Seven qubits required 50.6% fewer routed controlled-Z gates on the selected subgraphs. On 3,080 Banking77 examples, expanding the register from seven to eight qubits with 127 hash buckets preserved every ideal prediction, while the dense implementation more than doubled its controlled-X count. Increasing the number of buckets to 255 at eight qubits raised ideal accuracy from 65.29% to 70.81%. A ten-qubit refit preserved all predictions at 255 buckets. With 1,023 buckets, ideal accuracy reached 75.62%, compared with 89.09% for logistic regression on the same features. On AG News, increasing both width and projection rank raised ideal accuracy by 2.68 points. At 4,096 shots, the sampled difference was -0.14 points. Under modeled gate errors, however, all three eight-qubit probes approached the class distribution of a maximally mixed register. These results separate the effects of feature dimension, circuit cost, sampling, and gate noise.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36062) | 2026-12-23
