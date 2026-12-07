---
title: "Predicting when hybrid quantum models fail on hardware: a case study on quantum PDE solvers"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07547"
summary: "arXiv:2612.07547v1 Announce Type: new Abstract: Hybrid quantum machine-learning models pass the measured outputs of a small quantum circuit to a classical network. Such models are almost always develo"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07547v1 Announce Type: new Abstract: Hybrid quantum machine-learning models pass the measured outputs of a small quantum circuit to a classical network. Such models are almost always developed on noiseless simulators, but real quantum computers return noisy measurements, so a model that does well in simulation can fail on hardware. We show that this failure can be anticipated before any hardware is used, using a single number quickly computable on a laptop: the gain, which measures how strongly the classical readout magnifies errors in the circuit's measurements. A first-order error-propagation argument bounds the error that hardware adds to any such model by the gain times the measurement error, independent of the task. We test this on quantum physics-informed neural networks (QPINNs), which solve differential equations and allow exact error measurement. Across 61 evaluations of 22 trained models on four backends, including the real IonQ Forte and IBM Marrakesh quantum processors, hardware error follows the gain as a power law, err approx 19,G^{0.45}, with R^2 = 0.86, while accuracy in noiseless simulation does not: a model with 0.84% simulated error but gain 36 returned 93-97% error on both machines, while one with 1.70% simulated error and gain 3.7 returned 33-38%. Encodings that let the input reach the circuit flexibly produce low-gain models that transfer to hardware. The fitted constants are specific to our protocol, and testing the relation on other hybrid architectures and tasks is the natural next step. We make no claim of quantum advantage. Our claim is narrower but practical: before paying for quantum hardware, measure the gain.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07547) | 2026-12-07
