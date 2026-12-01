---
title: "Causal First-Valid Work-Ticket Lotteries: Quantum Work Proportionality by Separating Work Validity from Reward Allocation"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3116"
summary: "Quantum search complicates attempts to reward participants in proportion to work. Motivated by Park and Spooner (2023)’s superlinearity barrier, we study a bounded allocation experiment. Specifically,"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

Quantum search complicates attempts to reward participants in proportion to work. Motivated by Park and Spooner (2023)’s superlinearity barrier, we study a bounded allocation experiment. Specifically, participants freeze authenticated claims to work-oracle values. In this setting, a ticket is valid when its value is correct, not when it satisfies a rarity requirement; the first accepted opening wins. The ideal selector makes fresh uniform draws from the frozen positions, with replacement. Each complete request resolves before the next draw is revealed. Future draws remain hidden from systems that can affect the run. We count every adversarial work-oracle call before freeze. A pre-freeze call by another system also counts in full whenever its quantum input has a nonzero component on adversarial work inputs. Let q bound this count. Let h ≥ 1 be a lower bound on qualifying honest positions: in the ordinary execution, a complete request to such a position must accept its genuine authenticated opening or terminate without an adversarial win. With immutable claims and the stated processing, population and query bounds, the adver- sary’s winning probability with the ideal selector is at most q/(q + h) plus explicit work-output, binding and extraction errors. This probability includes runs with no winner. A separate com- parison guarantee transfers the bound to a real selector, adding its error once. An independent zero-work bound needs no honest-availability promise. Extraction is a proof operation, but it can disturb later quantum responses. We use ordinary execution to analyze honest stopping and early extraction to count work candidates. A bounded signed score connects these arguments without assuming equal stopping counts. The theorem applies to the adopted model with bounded finite active memory. Lean checks finite components and their composition for represented executions; conventional proofs justify the model interpretation and the full theorem. No distributed selector or consensus protocol is constructed.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3116) | 2026-11-29
