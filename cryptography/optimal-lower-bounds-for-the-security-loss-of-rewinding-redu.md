---
title: "Optimal Lower Bounds for the Security Loss of Rewinding Reductions"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3584"
summary: "In this paper, we investigate the security loss of black-box reductions in the standard model, i.e., the gap between the resources required to break a scheme versus the underlying hard problem. Most k"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

In this paper, we investigate the security loss of black-box reductions in the standard model, i.e., the gap between the resources required to break a scheme versus the underlying hard problem. Most known lower bounds on the security loss only apply to reductions that run the adversary straight-line or rewind it in a sequential fashion, and do not cover nested rewinding, where the reduction starts or rewinds one execution of the adversary while another is still in progress. For unique signatures, Coron (EUROCRYPT 2002) showed that reductions that run the adversary a bounded number of times sequentially must incur a loss linear in the number q of signature queries. For reductions that may use nested rewinding, Morgan and Pass (TCC 2018) showed a loss of Omega(sqrt{q}). This leaves open whether nested rewinding can circumvent Coron's lower bound and achieve a security loss of o(q). We resolve this question negatively, showing that every black-box reduction to a non-interactive assumption, even one allowing nested rewinding, must incur a security loss of at least q/2. As a direct corollary, we obtain an Omega(n) lower bound for nested rewinding reductions for NIKE schemes with unique secret keys, such as Diffie--Hellman, where n is the number of users. This complements the Omega(n^2) bound of Bader et al. (EUROCRYPT 2016), which applies only to simple reductions that rewind the adversary sequentially.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3584) | 2026-12-23
