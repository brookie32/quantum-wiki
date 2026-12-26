---
title: "How (actually) Private are  Shuffle-DP Protocols for Frequency Estimation?"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3616"
summary: "A fundamental theoretical question underlying the design and analysis of shuffle-DP protocols is: what is the actual privacy leakage of a protocol? This question remains unresolved for multi-message p"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

A fundamental theoretical question underlying the design and analysis of shuffle-DP protocols is: what is the actual privacy leakage of a protocol? This question remains unresolved for multi-message protocols, a major class in the shuffle model. We investigate protocols for frequency estimation and show that classic (epsilon, elta)-DP is a computationally complex and elusive metric. It often yields loose privacy bounds and complicates comparisons across different parameter pairs due to its two-parameter nature. Using state-of-the-art numerical accounting technique, we identify significant and unpredictable gaps between the existing privacy bounds and actual privacy leakage, potentially leading to misleading conclusions about protocol properties. To address these limitations, we present the first application of mutual information differential privacy (MI-DP) to shuffle-DP and propose a precise, single-parameter privacy metric for fair protocol comparisons. Building on this metric, we further revisit the utility and communication of representative protocols. We further design a new k-weight (KW) protocol based on subset-selection (SS) mechanism, the state-of-the-art LDP randomizer, to examine whether the optimality in LDP can be transferred to shuffle model. Our analysis reveals three new insights. First, the largely overlooked PureDUMP achieves the highest utility. Second, local hashing, a widely adopted technique for communication compression, is not the optimal scheme. Third, optimality under LDP does not guarantee the highest estimation accuracy in the shuffle model.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3616) | 2026-12-24
