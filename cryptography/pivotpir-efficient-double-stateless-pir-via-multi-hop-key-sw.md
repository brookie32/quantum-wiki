---
title: "PivotPIR: Efficient Double-Stateless PIR via Multi-Hop Key Switching"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3302"
summary: "Private information retrieval (PIR) lets a client retrieve a database record without revealing which record it requests. State-of-the-art single-server PIR schemes either require the client to send, o"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Private information retrieval (PIR) lets a client retrieve a database record without revealing which record it requests. State-of-the-art single-server PIR schemes either require the client to send, or require the server to store, a large amount of auxiliary data. Some also rely on expensive database preprocessing, which makes database updates costly. To address these problems, we present PivotPIR, a single-server PIR scheme with low communication, efficient server computation, no per-client server storage, no client storage, and efficient database updates. At the core of PivotPIR is a technique we call Multi-Hop Key Switching, which significantly reduces the auxiliary data. In our experiments on a single CPU core, PivotPIR answers a query with 251 KB of total communication, achieves over 7 GB/s server computation throughput, and supports database updates in under one second per record. On an H100 GPU, the server throughput exceeds 2.7 TB/s and updating a record takes about 2 milliseconds.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3302) | 2026-12-11
