---
title: "Public-Key PCFs for All-But-One OT Correlations, and Applications"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3593"
summary: "We introduce a new pseudorandom correlation function (PCF) for the all-but-one oblivious transfer correlation, where one party gets n random values (v_i)_{ileq n} and the other receives (j, (v_i)_{ine"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

We introduce a new pseudorandom correlation function (PCF) for the all-but-one oblivious transfer correlation, where one party gets n random values (v_i)_{ileq n} and the other receives (j, (v_i)_{ineq j}) for a random j in {1, ots, n}. To our knowledge, this is the first efficient PCF for this standard correlation. Our PCF also admits a public-key setup. All-but-one oblivious transfers can be non-interactively converted into various other useful correlations, such as oblivious linear evaluation (OLE) and vector OLE over small rings. Applying this conversion to our construction also yields the most efficient PCF to date for OLEs over small rings. At a technical level, we generalize the recent PCF framework of (Bui et al., Eurocrypt 2024), combine it with a "sparse learning-with-rounding (LWR)" variant recently introduced in (Agarwal et al., Crypto 2024), and introduce a number of additional optimizations to improve its performance. To increase confidence in the sparse-LWR assumption, we provide an extensive cryptanalysis of the candidate, covering all known attacks from the literature, and we identify new attacks that outperform them. We use our analysis of the assumption to select parameters which we conjecture to provide 128 bits of security, and evaluate the performance of our PCF with an implementation. Using our PCF, we explore several applications to secure computation, including OLE over large fields and threshold signatures, private information retrieval with minimal communication, and more.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3593) | 2026-12-23
