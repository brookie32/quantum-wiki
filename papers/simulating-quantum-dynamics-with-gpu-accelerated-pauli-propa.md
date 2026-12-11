---
title: "Simulating Quantum Dynamics with GPU-Accelerated Pauli Propagation Beyond Trotter"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.15253"
summary: "arXiv:2612.15253v2 Announce Type: replace Abstract: We develop a Pauli propagation method that replaces Trotter-based algorithms with a Jacobi-Anger approximation to the solution of Liouville's equati"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.15253v2 Announce Type: replace Abstract: We develop a Pauli propagation method that replaces Trotter-based algorithms with a Jacobi-Anger approximation to the solution of Liouville's equation O(t) = e^{i L t} irc O, where L irc O = [H, O]. We compare our implementation on one H100 GPU against the leading CPU and GPU Trotter implementations, Monoprop on a 64-core node and cuPauliProp on the same H100, and find three main benefits. First, the Liouvillian is more efficient on Hamiltonians that do not exhibit clear commutator structure. At hi = 10^{-6} it is up to 16 times faster over Lithium Hydride (cc-pVDZ) and Methane (STO-6G) at comparable or lower error, and on the Sachdev-Ye-Kitaev (SYK) model with n = 20 modes it reaches errors 33 to 70 times lower in at most 2.7 times the runtime. Second, whereas Trotter must balance step size against truncation, provable log(1/arepsilon) error scaling leaves the truncation cutoff hi as the Liouvillian's only parameter to tune. On the one-dimensional Heisenberg model at t = 6, where Trotter is expected to perform well, the untuned Liouvillian at the smallest cutoff completed has 2.2 to 6.3 times lower error than second order Trotter at three of the five step sizes we ran; at the other two, Trotter has at most 2.6 times lower error. Third, we demonstrate GPU acceleration of commutator kernels. The runtimes of our method are 12.8 to 18.5 times faster on an H100 compared to 64 CPU threads and in terms of the number of Pauli strings processed per second per Trotter step or commutator we observe a 1.5 to 6.2 times improvement of the Liouvillian compared to state-of-the-art Trotter based propagations.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.15253) | 2026-12-11
