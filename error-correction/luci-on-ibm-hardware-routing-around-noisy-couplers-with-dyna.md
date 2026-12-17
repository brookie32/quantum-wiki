---
title: "LUCI on IBM Hardware: Routing Around Noisy Couplers with Dynamic Codes"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2607.01887"
summary: "arXiv:2607.01887v2 Announce Type: replace Abstract: Long-lived logical qubits are essential for fault-tolerant quantum computation. However, the practical performance of traditional error correction p"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2607.01887v2 Announce Type: replace Abstract: Long-lived logical qubits are essential for fault-tolerant quantum computation. However, the practical performance of traditional error correction protocols relies on performing specific syndrome circuits, causing vulnerability to hardware defects and imposing rigid connectivity constraints. Recent theoretical findings have proposed that flexible subroutine circuits within the LUCI framework can maintain space-time distance in the presence of isolated or broken components, albeit at the expense of temporal distance. However, these approaches have solely targeted defect avoidance and have not yet been demonstrated to suppress errors with reduced temporal distances on physical hardware. In this work, we propose a reset-free scenario for the LUCI framework and experimentally benchmark it on IBM quantum hardware. By asymmetrically scaling the X or Z distance, we compare our reset-free approach against the standard surface code and successfully demonstrate error suppression ratios for targeted logical Pauli errors. rev{Although its stabilizers evolve dynamically between two alternating rounds, the LUCI framework remains competitive with the rotated surface code implementation.} In the LUCI framework, we observe error suppression of rev{1.39(8)} for logical X errors and rev{1.43(14)} for logical Z errors, whereas the standard approach yields rev{1.11(13) and 2.17(13)}, respectively. These results demonstrate that dynamic codes outperform standard methods by avoiding highly noisy components, even without physical defects, while preserving logical boundaries. Our findings challenge the conventional dependency on static fault-tolerant architectures by verifying the feasibility and efficacy of the LUCI framework on physical hardware and pave the way for hybrid, hardware-compatible code designs in quantum computing.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2607.01887) | 2026-12-17
