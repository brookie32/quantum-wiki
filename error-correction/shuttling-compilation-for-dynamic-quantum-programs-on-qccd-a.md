---
title: "Shuttling Compilation for Dynamic Quantum Programs on QCCD Architectures"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25317"
summary: "arXiv:2612.25317v1 Announce Type: new Abstract: Dynamic quantum programs use branches and loops, e.g., to react to mid-circuit measurements, a capability required by many fault-tolerant protocols. On "
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25317v1 Announce Type: new Abstract: Dynamic quantum programs use branches and loops, e.g., to react to mid-circuit measurements, a capability required by many fault-tolerant protocols. On Quantum Charge-Coupled Device (QCCD) architectures, this control flow also determines when and where ions must be transported, since gates, measurements, and resets can only be executed in localized processing zones. However, existing general-purpose shuttling compilers target static circuits and thus do not natively support such programs. In this work, we comprehensively discuss how such compilers can nevertheless realize dynamic programs by resolving the control flow at compile time. We show that basic approaches cause either exponential compilation effort (to the point where compilations would take years) or substantial avoidable transport overhead, and that maintaining reliability with bounded conditional loops creates a scalability barrier. Building on these insights, we then present the first open ahead-of-time shuttling compiler for general QCCD architectures that preserves nested control flow and thereby avoids both overheads and this barrier. Evaluations on relevant fault-tolerant protocols confirm the analysis. In adaptive error correction, the presented compiler avoids the exponential compilation effort and the unnecessary transport overhead. In repeat-until-success state preparation, it natively supports the conditional loop and thus avoids the scalability barrier. The implementation is publicly available at https://github.com/munich-quantum-toolkit/ionshuttler.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25317) | 2026-12-17
