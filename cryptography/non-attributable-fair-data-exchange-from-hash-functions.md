---
title: "Non-Attributable Fair Data Exchange from Hash Functions"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3512"
summary: "Fair data exchange (FDE) lets a seller trade data for a payment without a trusted intermediary, and guarantees fairness as atomicity: the buyer obtains the data if and only if the seller is paid. Once"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Fair data exchange (FDE) lets a seller trade data for a payment without a trusted intermediary, and guarantees fairness as atomicity: the buyer obtains the data if and only if the seller is paid. Once the data is sold, however, nothing stops the buyer from redistributing it, so we ask which part of the resulting harm cryptography can mitigate. Consider a market for personal data: a redistributed copy alone gives other buyers little reason to buy it, since it does not come from the owner of the data. Redistribution harms the seller most when a reseller can prove that its copy is the data the seller sells, since the copy would then absorb the demand for the original at once; existing FDE protocols make such proofs easy. We introduce non-attributability, which requires that nothing a buyer obtains from an exchange convince an outside judge that the resold data is the committed data. Evidence leaks through the seller's proof, timestamped ciphertexts, and even the timing of messages. We construct a non-attributable FDE protocol from hash functions only, in which the buyer can fabricate a view of the exchange that is indistinguishable from a real one, and the seller's proving time does not depend on the size of the data. With Binius64, for a 1 GiB file on an Apple M3 Pro, the seller commits once in 1.5 s and then spends 1.3 s per sale, of which proof generation takes about 0.55 s regardless of the file size.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3512) | 2026-12-21
