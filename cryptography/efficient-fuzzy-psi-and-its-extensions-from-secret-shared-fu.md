---
title: "Efficient Fuzzy PSI and Its Extensions from Secret-shared Fuzzy Matching"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3541"
summary: "Fuzzy private set intersection (fuzzy PSI) enables the receiver to learn the sender points lying within distance elta of its own set. A line of work has made progress toward efficient fuzzy PSI under "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Fuzzy private set intersection (fuzzy PSI) enables the receiver to learn the sender points lying within distance elta of its own set. A line of work has made progress toward efficient fuzzy PSI under practical one-sided assumptions, yet these constructions couple candidate identification with coordinate-wise interval tests and thus incur an amortized per-candidate communication cost of O(d(kappa+lambda)logelta). Meanwhile, the one-sided assumption leaves one party's input unconstrained and thereby admits many-to-one matches, which poses additional challenges to the extensions of fuzzy PSI with sender privacy (fuzzy PSI-SP) and fuzzy PSI cardinality (fuzzy PSI-CA): existing fuzzy PSI-SP protocols may leak matching multiplicities, and fuzzy PSI-CA protocols may overcount matched sender points. To address these challenges, we propose a new framework for fuzzy PSI and its extensions. Our core building block is a secret-shared fuzzy matching (ssFMat) protocol that separates private candidate identification from the distance check, reducing the amortized per-candidate communication cost to O(kappa+lambda+dlogelta). The ssFMat protocol yields standard fuzzy PSI directly, and we non-trivially extend it to fuzzy PSI-SP and fuzzy PSI-CA through a customized deduplication protocol that rules out multiplicity leakage and overcounting. We implement our protocols and evaluate them across a range of parameter settings. Against Yang et al. (CCS'26), our standard fuzzy PSI achieves up to 20imes faster WAN running time and up to 26imes lower communication. For the extensions, we achieve up to 89imes speedup and up to 140imes communication reduction over van Baarsen and Pu (EUROCRYPT'24) and Dang et al. (CCS'25).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3541) | 2026-12-22
