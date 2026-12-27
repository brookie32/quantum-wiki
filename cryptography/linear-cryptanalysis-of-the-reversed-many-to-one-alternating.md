---
title: "Linear Cryptanalysis of the Reversed Many-to-One Alternating Moduli Weak PRF"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3629"
summary: "At CRYPTO 2024, Alamati et al. introduced four weak pseudorandom functions (wPRFs) based on alternating moduli between F_2 and F_3. Sub-2^lambda attacks are known for three of them, but none for the r"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

At CRYPTO 2024, Alamati et al. introduced four weak pseudorandom functions (wPRFs) based on alternating moduli between F_2 and F_3. Sub-2^lambda attacks are known for three of them, but none for the remaining variant, Reversed Many-to-One. We give a linear distinguisher for it with constant advantage, using 2^{0.698lambda} complexity; to our knowledge this is the first sub-2^lambda result for Reversed Many-to-One. The attack stems from the simple fact that the conversion from F_3 to F_2 is biased: a uniform F_3 value is mapped to 1 with probability 1/3. Although the final public binary matrix B compresses 2lambda such bits into lambda output bits, it does not remove the bias. Thus, if the row space of B contains a word of weight d, the corresponding output parity has correlation 3^{-d}, and Theta(9^{d}) samples distinguish the wPRF from random with constant advantage. Since the lambdaimes2lambda compression matrix B has minimum distance dapprox0.220lambda and a word of that weight can be found with 2^{lambda/2} complexity, our distinguisher has 9^{0.220lambda}=2^{0.698lambda} complexity. The distinguisher is experimentally validated up to lambda=40. We also show that the exponent 0.698 is optimal among the output-only tests, i.e., the tests that read only the outputs: no such test reaches constant advantage with fewer than 2^{0.698lambda-o(lambda)} samples. This bound is of independent interest.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3629) | 2026-12-25
