---
title: "Efficient Third-Party Private Set Operations from Symmetric-Key Primitives"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3668"
summary: "Third-party private set intersection (TP-PSI) enables an inputless receiver Q to learn the intersection of two data holders' sets while revealing nothing else. Yeo and Ying (USENIX Security 2025) gene"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Third-party private set intersection (TP-PSI) enables an inputless receiver Q to learn the intersection of two data holders' sets while revealing nothing else. Yeo and Ying (USENIX Security 2025) generalized this setting to N data holders as multi-party TP-PSI (MP-TP-PSI), together with two further operations: private set difference (PSD), where Q learns the elements held by one party but not the other (X_1setminus X_2), and private symmetric difference (PSymD), where Q learns the elements held by exactly one of two parties (X_1riangle X_2). However, their separate purpose-built protocols are based on polynomial root-finding or homomorphic encryption, resulting in substantial overhead. In this work, we develop efficient symmetric-key realizations of these and additional operations through two complementary contributions: We introduce an ideal functionality for multi-party third-party private set operations, parameterized by a membership predicate that determines which elements are selected and an output map that specifies what Q learns about them. It captures existing third-party set operations and supports richer variants within the same abstraction. In particular, we realize MP-TP labeled PSI, which returns labels attached to common elements; MP-TP-PSD, which identifies reference-set records that are not jointly confirmed by all other data holders; and MP-TP-PSI with aggregation, which returns the common intersection together with an aggregate over payloads associated with its elements. We realize all these operations from symmetric-key primitives alone. For intersection and difference operations, a new primitive, the multi-party third-party private membership test (MP-TP-PMT), reveals to Q an ordered vector marking which elements of a randomly ordered reference set lie in the common intersection. Combined with an oblivious-transfer-based selection, it realizes these operations. We provide two MP-TP-PMT protocols: one assumes non-collusion between two designated holders; the other achieves maximum-collusion security. For TP-PSymD, a separate two-party construction uses the same membership-testing machinery to give the two parties secret shares of which elements to keep, then mask and merge them through an oblivious shuffle before revealing the result to Q. Compared to the state of the art, our online runtime is 3.6imes--858imes faster for intersection, 2.3imes--998imes faster for set difference, and 2.7imes--4064imes faster for symmetric difference, at a modest communication overhead for intersection and lower communication for the two difference operations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3668) | 2026-12-30
