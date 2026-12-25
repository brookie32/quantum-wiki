---
title: "SMAP: Content Moderation for E2EE Messaging with Transparency and Robustness"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3566"
summary: "End-to-end encrypted (E2EE) messaging requires moderation to prevent the spread of harmful messages. Such moderation must protect users from censorship by the service provider, preserve E2EE confident"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

End-to-end encrypted (E2EE) messaging requires moderation to prevent the spread of harmful messages. Such moderation must protect users from censorship by the service provider, preserve E2EE confidentiality, and prevent evasion by colluding users, but no existing approach satisfies all three. To fill this gap, we formalize Secure Messaging with Auditable Policy filtering (SMAP), a model that publishes the classifier to prevent censorship, reveals no more to the provider than unmoderated E2EE, and enforces moderation against colluding users. However, publishing the classifier lets a malicious sender test harmful messages locally and reuse one misclassified as benign. SMAP therefore defines the classifier as a probabilistic algorithm taking per-message randomness unpredictable to the sender, so no single message guarantees repeated delivery. Next, we propose OnlyOne, an instantiation of SMAP in which, using zero-knowledge proofs (ZKPs), the sender proves to the provider that each message is filtered by the public classifier. To assess its practicality for image messaging, we implement OnlyOne with a ResNet-50-based probabilistic classifier and a ZKP system that accelerates client-side proving for public classifiers. We achieve a per-message computation latency of about 12 s from a smartphone (under 6 s from a 16-thread mini-PC), including about 0.3 s for verification by the provider on the mini-PC. Finally, because real harmful messages cannot be used, we evaluate this classifier on a proxy task and show that it limits the delivery of harmful images and mitigates evasion compared with deterministic baselines.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3566) | 2026-12-23
