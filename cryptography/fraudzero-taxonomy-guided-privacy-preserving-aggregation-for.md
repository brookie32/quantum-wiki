---
title: "FraudZero: Taxonomy-Guided Privacy-Preserving Aggregation for Cross-Institution Fraud Reporting"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3511"
summary: "Financial institutions hold detailed fraud records but face privacy and commercial constraints when sharing them. We present FraudZero, an application architecture that combines shared fraud-category "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Financial institutions hold detailed fraud records but face privacy and commercial constraints when sharing them. We present FraudZero, an application architecture that combines shared fraud-category definitions with verifiable distributed aggregation functions (VDAFs) for cross-institution statistical reporting. Institutions locally encode predefined fraud measurements and submit secret-shared inputs to independently operated aggregators; an authorised collector reconstructs only the aggregate result. The prototype uses Prio3 with three aggregators and supports bounded sums and Boolean counts. We evaluate workloads of 10--10,000 synthetic inputs and distinguish per-input cryptographic costs from the sequential-submission overhead of the benchmark harness. At 10,000 inputs, measured end-to-end throughput is 17.1 inputs/s for sum and 10.0 inputs/s for count under this sequential harness; these results are not estimates of concurrent production capacity. The contribution is a domain-specific reporting architecture and a distributed implementation study, not a new VDAF construction. We identify limitations concerning taxonomy consistency, small-cohort inference, reporting truthfulness, and the absence of realistic multi-category and concurrent-deployment experiments.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3511) | 2026-12-21
