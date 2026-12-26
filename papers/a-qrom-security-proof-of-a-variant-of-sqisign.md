---
title: "A QROM security proof of (a variant of) SQIsign"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3614"
summary: "SQIsign is a compact isogeny-based signature scheme and a third-round candidate in NIST's additional-signatures standardization process. Its classical security proof relies on the 2-soundness of the u"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

SQIsign is a compact isogeny-based signature scheme and a third-round candidate in NIST's additional-signatures standardization process. Its classical security proof relies on the 2-soundness of the underlying Sigma-protocol, and rewinding the adversary to produce a contradiction. However, such rewinding cannot be carried out on quantum adversaries in general, and 2-soundness does not suffice to prove security against quantum adversaries. A stronger property, "collapsing" is required to make the rewinding argument go through. Previously, SQIsign was not known to be collapsing. We give a proof of QROM security for a modified SQIsign protocol against quantum adversaries. The modification samples the challenge uniformly from its specified set of cyclic challenge kernels and accepts only odd-degree responses, which cannot backtrack the challenge. We prove that this SQIsign variant satisfies (a weaker but sufficient notion of) collapsing, under a fine-grained OneEnd assumption. We do this by building on the concurrent works of Zhandry, and Cao and Xue (Crypto 2022), which (when adapted to our context) shows that a sigma protocol that satisfies "same-challenge 2-soundness" is also collapsing, as long as the number of valid responses is at most polynomial. Although the number of valid responses need not be polynomial, we show that it is at most any chosen superpolynomial cutoff except with negligible probability. A fine-grained version of Zhandry's theorem then gives reduced-response collapsing. Additionally, we adapt the theorems of Zhandry (Crypto 2022) and Liu-Zhandry (Crypto 2019) to require a bound only on a canonical reduced response. This is crucial for the fast-verification version of SQIsign, whose additional auxiliary response isogeny makes the number of valid full representations exponential.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3614) | 2026-12-24
