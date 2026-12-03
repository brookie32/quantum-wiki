---
title: "SIMD-Aware Homomorphic Compression and Application to Private Database Query"
date: "2026-11-30"
updated: "2026-12-03"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3131"
summary: "In a Private Database Query (PDQ) protocol, a server maintains a database, and users submit queries to retrieve records that satisfy specific conditions without revealing their interests to the server"
last_verified: "2026-12-03"
review_by: "2027-03-03"
stale: false
---

In a Private Database Query (PDQ) protocol, a server maintains a database, and users submit queries to retrieve records that satisfy specific conditions without revealing their interests to the server. Although homomorphic encryption (HE) provides a generic solution to PDQ, a naive approach leads to communication proportional to the database size. Consequently, a crucial step in HE-based PDQ protocols is homomorphic compression, which compresses encrypted sparse vectors representing query results with unknown non-zero indices into a dense form. However, prior compression schemes incur substantial computational overhead. We propose a new homomorphic compression scheme based on Newton's identity. Our scheme is characterized by its simple compression procedure that can fully leverage the SIMD parallelism of modern HE schemes. When applied to PDQ, the compression reduces to homomorphic matrix-vector multiplications with only a single multiplicative depth, leading to significantly improved performance compared to prior approaches, as we experimentally demonstrate.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3131) | 2026-11-30
