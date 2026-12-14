---
title: "Physics-inspired neural networks and the quasi-inverse of quantum channels"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2506.11716"
summary: "arXiv:2506.11716v3 Announce Type: replace Abstract: Quantum channels are not invertible in general. The quasi-inverse of a channel is the physically realizable map that maximally increases its average"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2506.11716v3 Announce Type: replace Abstract: Quantum channels are not invertible in general. The quasi-inverse of a channel is the physically realizable map that maximally increases its average fidelity or, equivalently for the channels considered here, maximally reduces its mean square trace distance. However, for channels with symmetric and positive affine matrices, which include Pauli channels with small error probabilities and the amplitude-damping channel, the quasi-inverse is the identity map. This work explores what neural networks learn when they are trained to invert qubit channels in this regime of small channel parameters, using a loss function that respects the physical constraint that lost information cannot be recovered. We introduce a physics-inspired loss function based on the mean of the square of the modified trace distance (MSMTD), in which the target is the input Bloch vector scaled by the length of the Bloch vector of the channel output, so that the neural network is not driven to increase the length of the Bloch vector. The Kraus operators of the learned maps were obtained by performing quantum process tomography on the trained neural networks. For error probabilities up to 0.09, the learned maps are completely positive and trace-preserving (CPTP), and we show that this property results from a contraction induced by the mixed training states rather than from the loss function itself. The learned maps reduce the MSMTD by about 60%, but they contract the Bloch vector, lower the average fidelity, and raise the mean square trace distance, consistent with the fact that no CPTP map can improve either quantity for these channels. Minimizing the MSMTD and finding the quasi-inverse are therefore distinct tasks.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2506.11716) | 2026-12-14
