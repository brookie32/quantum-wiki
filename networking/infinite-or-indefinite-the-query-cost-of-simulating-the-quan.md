---
title: "Infinite or Indefinite: The Query Cost of Simulating the Quantum Switch"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "networking"
tags: [networking, arxiv-quant-ph]
url: "https://arxiv.org/abs/2611.16229"
summary: "arXiv:2611.16229v2 Announce Type: replace Abstract: The quantum switch applies two unknown channels in a superposition of orders with one call to each. In dimension dge2, no finite ordinary circuit ca"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2611.16229v2 Announce Type: replace Abstract: The quantum switch applies two unknown channels in a superposition of orders with one call to each. In dimension dge2, no finite ordinary circuit can do this exactly for all channels, even when both boxes implement the same fair mixture of two unknown unitaries. At fixed positive error below 1/2 in half the diamond norm, the quadratic cost in d was known. Earlier simulations used O(d^2/arepsilon) calls for error arepsilon. Optimal storage and retrieval of a single channel reduces this to O(d^2/arepsilon^{1/2}). We break this barrier with a fixed three-batch circuit using O(d^2/arepsilon^{1/3}) calls. For any fixed 0<arepsilon_0<1/2, we prove a matching lower bound for all 0<arepsilonlearepsilon_0, even for identical channels of unrestricted Kraus rank and control |+rangle. With separate call budgets 1le M_Ale M_B, the optimal worst-case error over all pairs is Theta(min{1,d^2/M_A}min{1,d^2/M_B}^2). The switch can also save exponentially many calls when we ask for just one output bit. In a noise test motivated by quantum error correction, a device makes an unread measurement in a hidden basis. Reusing a single Haar basis gives dephasing, while drawing a fresh one on every call gives depolarizing noise. The two channels have the same average gate fidelity. Switching two calls and measuring the control distinguishes them with bounded error in O(1) trials. Ordinary circuits need Omega(sqrt d) calls, exponentially many in the number of qubits. All lower bounds allow adaptive queries and unlimited quantum memory.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2611.16229) | 2026-12-22
