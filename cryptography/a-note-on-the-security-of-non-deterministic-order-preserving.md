---
title: "A Note on the Security of Non-Deterministic Order-Preserving Encryption"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3305"
summary: "As an important technique for performing range queries in encrypted databases, order-preserving encryption (OPE) has been studied for over twenty years. However, its security is still unclear and cont"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

As an important technique for performing range queries in encrypted databases, order-preserving encryption (OPE) has been studied for over twenty years. However, its security is still unclear and controversial. Specifically, as deterministic OPE schemes (which directly leak plaintext frequency) have been extensively proven insecure and should not be deployed, a body of work in the last decade focuses on non-deterministic OPE to enhance the security and suggests it as a new promising direction. However, the security of non-deterministic OPE remains questionable to date. All existing non-deterministic OPE schemes actually follow a security notion named indistinguishability under frequency-analyzing ordered chosen-plaintext attack (IND-FAOCPA), which has been formally proven unachievable in its standard form. Moreover, these schemes were empirically broken in real-world datasets even under a very weak and practical threat model. These raise a crucial open problem: Can non-deterministic OPE provide meaningful security guarantees in practice? In this paper, we propose an achievable security notion for non-deterministic OPE named indistinguishability under chosen-distribution attack (IND-CDA) to define distribution-hiding OPE, which implies that an OPE scheme leaks nothing about the plaintext distribution when plaintexts are independently sampled from the same underlying distribution. To demonstrate that this notion is achievable, we provide formal security proofs for two methods to construct distribution-hiding OPE.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3305) | 2026-12-11
