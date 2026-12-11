---
title: "Scaling Laws for Neural Quantum Error Decoding"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.02250"
summary: "arXiv:2612.02250v2 Announce Type: replace Abstract: We derive geometric and noise scaling laws for predictive information in quantum error correction (QEC) and use them to guide the design of generati"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.02250v2 Announce Type: replace Abstract: We derive geometric and noise scaling laws for predictive information in quantum error correction (QEC) and use them to guide the design of generative neural decoders. For finite Calderbank-Shor-Steane (CSS) codes under independent Pauli noise, the mutual information across a cut in the joint syndrome-logical distribution has a leading low-noise term proportional to plog_2(1/p). Its coefficient is a channel-weighted count of single faults affecting both sides of the cut, linking code geometry and noise to a necessary memory bound for recurrent neural network (RNN) decoders. Exact and Monte Carlo calculations test the information scaling for toric, 2D color, and bivariate-bicycle (BB) codes. We use the geometric coefficient and noise dependence to calibrate empirical RNN-width relations and select candidate widths under likelihood-based criteria. Furthermore, optimizing the syndrome ordering and stabilizer-equivalent logical representative actively reshapes these scaling laws, lowering the required hidden width and improving trainability without altering the decoder architecture. Together, these results connect the physical fault structure of QEC codes to practical choices of neural decoder capacity and representation.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.02250) | 2026-12-11
