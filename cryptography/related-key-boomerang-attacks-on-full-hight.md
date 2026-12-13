---
title: "Related-Key Boomerang Attacks on Full HIGHT"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3341"
summary: "HIGHT is a lightweight block cipher standardized in ISO/IEC 18033-3 and TTAS.KO-12.0040/R1 and deployed in KCMVP-validated modules. It has a 64-bit block and a 128-bit key. The best previous full-roun"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

HIGHT is a lightweight block cipher standardized in ISO/IEC 18033-3 and TTAS.KO-12.0040/R1 and deployed in KCMVP-validated modules. It has a 64-bit block and a 128-bit key. The best previous full-round attack, the four-related-key rectangle of Koo, Hong, and Kwon at ICISC 2010, requires 2^{123} encryptions on a class of 2^{126} keys. We construct 29-round related-key boomerang distinguishers from a periodicity in HIGHT's additive key schedule. Three master-key bytes sustain a short pulse of state difference that disappears every four rounds. The two legs constrain disjoint triples of key bytes, so their key-schedule carry conditions are independent. In the first family, the two differences meet on opposite branches of a four-round Feistel switch. The resulting adaptive attack recovers all 128 bits of full 32-round HIGHT, including both whitening layers, on a class of 2^{103} keys. Its modeled cost is 2^{65} encryptions, with a 5 MiB active structure buffer and at most 2^{63} distinct blocks per key. This improves on the ICISC 2010 attack by a factor of roughly 2^{58} and on exhaustive search within our class by a factor of roughly 2^{38}. A second family reaches 2^{110} keys at an arithmetic cost of 2^{64}–2^{64} encryptions, using large offline tables or external storage. We tested the recovery mechanism on reduced-round instances with both whitening layers. On 25 rounds, black-box recovery of the full key took about 13 minutes on average on two GPUs. These results make predictable XOR offsets between HIGHT keys a concern for key derivation.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3341) | 2026-12-13
