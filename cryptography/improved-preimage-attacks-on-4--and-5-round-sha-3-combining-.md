---
title: "Improved Preimage Attacks on 4- and 5-Round SHA-3: Combining Internal Differentials with Linear Structures"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3635"
summary: "Internal differential cryptanalysis has recently advanced preimage attacks on round-reduced SHA-3, yet existing attacks remain limited by first-round degree-of-freedom shortages on the forward side an"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Internal differential cryptanalysis has recently advanced preimage attacks on round-reduced SHA-3, yet existing attacks remain limited by first-round degree-of-freedom shortages on the forward side and by either extra post-matching message blocks or quadratic digest constraints on the backward side. In this paper, we present improved preimage attacks on 4- and 5-round SHA3-224, SHA3-256, and SHA3-384 within an internal-differential meet-in-the-middle framework. On the forward side, we embed linear structures into period-32 internal differentials to preserve substantially more first-round degrees of freedom, allowing us to satisfy more internal-differential conditions across the first three rounds on SHA3-224/256 and overcome rate saturation on SHA3-384. On the backward side, we integrate last-round variable placement with direct digest matching—avoiding both extra post-matching message blocks and quadratic digest equations across all three variants uniformly—together with SAT modeling that minimizes weight-4 S-boxes in the second-to-last round. Our attacks achieve time complexities of 2^{125.31}, 2^{141.31}, and 2^{214.57} on 4-round SHA3-224, SHA3-256, and SHA3-384, and 2^{141.12}, 2^{161.49}, and 2^{290.97} on 5-round SHA3-224, SHA3-256, and SHA3-384. These results improve the best known preimage complexities on all five previously attacked instances and provide the first preimage attack on 5-round SHA3-384.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3635) | 2026-12-25
