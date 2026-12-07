---
title: "SNAP: a global synthesis protocol for quantum circuits"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.06657"
summary: "arXiv:2612.06657v1 Announce Type: new Abstract: In fault-tolerant quantum computation, one often needs to synthesize arbitrary single-qubit rotations into a discrete gate set such as Clifford+T. It is"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.06657v1 Announce Type: new Abstract: In fault-tolerant quantum computation, one often needs to synthesize arbitrary single-qubit rotations into a discrete gate set such as Clifford+T. It is commonly stated in the literature that these rotations are costly, especially when they need to be approximated to high precision. We introduce a synthesis method that can substantially reduce the cost of rotations for many applications of interest, such as state preparation and Trotterized time evolution. Instead of using the common approach where each rotation in the circuit is independently synthesized with a local error objective, we instead consider a global error objective. We build a library of "cheap" rotation angles which decompose into few T gates, and consider "snapping" a rotation angle to one of these cheap angles. The key idea is that with a global objective, we can efficiently estimate if the increased error from a SNAP can be recovered by modifying other angles in the quantum circuit. We find that the SNAP synthesis protocol gives substantial improvements for both state preparation and time evolution. Finally, we illustrate these improvements with an end-to-end resource analysis for a dynamic structure factor (DSF) calculation for a 1D XXZ chain on 80 qubits. For the largest circuit in the DSF calculations, we show that while local synthesis approaches would require 458k or 118k T gates (depending on the synthesis method), the SNAP protocol achieves the same error with 54k T gates.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.06657) | 2026-12-07
