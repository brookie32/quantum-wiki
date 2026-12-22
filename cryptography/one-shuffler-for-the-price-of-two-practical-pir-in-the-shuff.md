---
title: "One Shuffler for the Price of Two: Practical PIR in the Shuffle Model of DP"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3485"
summary: "Private information retrieval (PIR) is a cryptographic protocol enabling a wide range of privacy-preserving applications. However, even after decades of extensive study, it remains inefficient for pra"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Private information retrieval (PIR) is a cryptographic protocol enabling a wide range of privacy-preserving applications. However, even after decades of extensive study, it remains inefficient for practical deployments. Differential privacy (DP) offers a promising trade-off between privacy and efficiency. In this paper, we initiate the study of PIR in the shuffle model of DP. In the high-concurrency regime, where the number of simultaneous queries approaches or exceeds the database size, we show that PIR can be performed as efficiently as plaintext retrieval. For regimes where the number of simultaneous queries is sublinear in the database size, we partition the database into chunks and reuse a single global shuffle for both chunk selection and within-chunk retrieval, effectively using one shuffler for the price of two. Compared with the state-of-the-art DP-PIR protocol (USENIX Security '22), our scheme improves the computation time by 1.8imes--5.1imes and reduces the communication by 63imes--87imes. We further extend our architecture to yield a similarly simple and efficient private approximate nearest-neighbor (ANN) search protocol that, on a database of 10 million vectors, requires 222--820ms of computation per query.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3485) | 2026-12-20
