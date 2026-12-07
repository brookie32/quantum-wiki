---
title: "Agent Is All You Need: An Adaptive Learner for Code Distance Certification at Scale"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.06857"
summary: "arXiv:2612.06857v1 Announce Type: new Abstract: Code distance quantifies the protection provided by a quantum error-correcting code, yet computing it exactly is NP-hard in general. For large quantum l"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.06857v1 Announce Type: new Abstract: Code distance quantifies the protection provided by a quantum error-correcting code, yet computing it exactly is NP-hard in general. For large quantum low-density parity-check codes, exact distances often remain unresolved. We introduce a language-model agent that analyzes code structures to design and implement tailored algorithms on the fly, reformulating both search strategies and pruning rules for each code. Across 30 codes with up to 32,768 qubits, including 25 with previously unresolved distances, the agent determines exact distances for 26 codes and improves the best published upper bounds for eight. On five benchmark code distance searches, it requires 4-22 min, whereas an exhaustive solver takes 18 and 30 min on two and reaches a four-hour limit on the remaining three. The pruning rules used in the lower-bound searches are formally verified in Lean 4, providing machine-checked guarantees of their validity. These results suggest a new route to certifiable optimization through adaptive algorithm design guided by problem structure.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.06857) | 2026-12-07
