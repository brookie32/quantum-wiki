---
title: "A Tight Bucket-Capacity Analysis of Online Path ORAM Expansion"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3691"
summary: "Path ORAM is a well-known oblivious RAM protocol widely used to hide access patterns in outsourced cloud storage. It stores encrypted data blocks on the server in a complete binary tree of capacity-Z "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Path ORAM is a well-known oblivious RAM protocol widely used to hide access patterns in outsourced cloud storage. It stores encrypted data blocks on the server in a complete binary tree of capacity-Z buckets paired with a small client stash. In its standard form, this tree is fixed at setup, so once stored data exceeds the initial capacity, the client must rebuild the entire tree and interrupt query processing. To avoid full rebuilds, Bahi et al. (EUROCRYPT 2026) proposed Resizable Path ORAM (RPO), the first provable scheme that expands the tree incrementally across ongoing queries. However, RPO expands the tree in an unbalanced manner and permanently enlarges every bucket from the tight static minimum Z = 4 to Z = 6 to prove negligible stash overflow, making it costly in both storage and communication. An open problem is whether a more balanced expansion can better fit Path ORAM and preserve its static bucket capacity. In this paper, we study this question and provide a formal analysis and proof. Specifically, we prove that expanding the tree in the standard reverse-lexicographic order guarantees negligible stash-overflow probability for Path ORAM at Z = 4 without steady-state bandwidth overhead. Matching this static minimum removes the permanent bucket-size penalty of resizability, allowing Path ORAM to expand online seamlessly.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3691) | 2026-12-30
