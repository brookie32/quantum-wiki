---
title: "A Taxonomy of Invalid Cryptanalytic Attacks with Application to Chen et al.'s Synchronized CLAS"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3080"
summary: "Aggregate signatures are a fundamental primitive for compressing multiple signatures into a single short one. However, the literature on aggregate signatures has long been plagued by a two-fold confus"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

Aggregate signatures are a fundamental primitive for compressing multiple signatures into a single short one. However, the literature on aggregate signatures has long been plagued by a two-fold confusion: on the one hand, numerous schemes that have been proposed and widely cited as secure are in fact vulnerable to efficient attacks; on the other hand, genuinely secure schemes have been repeatedly claimed to be broken. To address this two-fold confusion, this paper introduces a systematic taxonomy of invalid cryptanalytic attacks on aggregate signature schemes. The taxonomy identifies three orthogonal criteria that an attack must satisfy to be considered valid. Applying this taxonomy to five published attacks on Chen et al.'s certificateless aggregate signature (CLAS) scheme, we demonstrate that all five fail to constitute a valid break. We further identify and correct a flaw in the original security reduction, independently confirming the scheme's chosen-messaget attack (CMA) security. Our analysis also shows that Chen et al.'s scheme remains the most efficient CMA-secure CLAS scheme to date. By providing a principled methodology for distinguishing genuine cryptanalysis from flawed attacks, the taxonomy helps curb a persistent problem in the aggregate signature literature: the wasteful ``break-and-fix'' cycle, in which invalid attacks spawn unnecessary improved schemes that address non-existent vulnerabilities.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3080) | 2026-11-27
