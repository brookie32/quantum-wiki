---
title: "Gust: Rate-Shifting Polynomial Commitments from General Linear Codes"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3570"
summary: "Hash-based multilinear polynomial commitments provide transparent setup and plausibly post-quantum security. STIR (CRYPTO 2024) and WHIR (EUROCRYPT 2025) demonstrate that decreasing the code rate duri"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Hash-based multilinear polynomial commitments provide transparent setup and plausibly post-quantum security. STIR (CRYPTO 2024) and WHIR (EUROCRYPT 2025) demonstrate that decreasing the code rate during opening can substantially reduce verifier queries and proof size. However, their rate-reduction techniques are specific to Reed-Solomon codes and rely on fields that support efficient fast Fourier transforms (FFTs) for encoding. Extending these benefits to general linear codes over arbitrary finite fields remains challenging. We present Gust, a field-agnostic, hash-based multilinear polynomial commitment scheme based on a new class of linear codes, called inflated codes. For base codes with constant positive relative distance over fields of size at least sigma^2, appending sparse random linear combinations of base-code symbols reduces the rate by a factor of sigma and, with high probability, amplifies the relative distance to 1-O(1/sigma). Each appended symbol depends on only O(logsigma) base-code symbols. Gust achieves the same asymptotic query complexity as STIR and WHIR, namely O(lambdaloglog N+log N), for general linear codes. We implement Gust over three different fields. At N=2^{28}, Gust over Goldilocks proves 3.26imes faster than WHIR while achieving comparable verification time and slightly smaller proofs. Over Mersenne-127, Gust reduces proof size by a factor of 10.4 and verification time by a factor of 5.61 compared with BaseFold (CRYPTO 2024). Over F_{2^{128}}, Gust achieves comparable prover time to Ligerito in Flock (ePrint 2026/1329) while reducing verification time by 46.8% and proof size by 27.5%, and proves 3.31imes faster than FRI-Binius (EUROCRYPT 2026) with approximately half the proof size.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3570) | 2026-12-23
