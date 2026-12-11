---
title: "Calibration-Based Noisy Simulators versus Real Quantum Hardware Across Sessions"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15947"
summary: "arXiv:2612.15947v1 Announce Type: new Abstract: Calibration-based noisy simulators are a common way to predict how a circuit will run on quantum hardware. We test that prediction on two IBM Heron proc"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15947v1 Announce Type: new Abstract: Calibration-based noisy simulators are a common way to predict how a circuit will run on quantum hardware. We test that prediction on two IBM Heron processors and IQM Garnet, running twelve circuits from four families (GHZ, Bernstein-Vazirani, Grover, QFT round trip) in seven sessions over five weeks and simulating every job with the calibration captured at submission. The simulator over-predicts fidelity on all three devices, by 0.085 to 0.114 on average (95% confidence intervals exclude zero), and the gap grows with two-qubit gate count, reaching 0.30 on QFT circuits. The device ranking was the same in every session, while session-to-session variation was significant on both IBM devices and only weakly related to calibration values. The estimated success probability, computed from calibration alone, predicts held-out fidelity nearly as well as the simulator (mean absolute error 0.085 vs. 0.079), and rescaling two error rates per device, fitted on the first three sessions, roughly halves the simulator's error on the four later ones. Raw data and code are openly available.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15947) | 2026-12-11
