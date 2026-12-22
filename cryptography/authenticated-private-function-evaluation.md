---
title: "Authenticated Private Function Evaluation"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3513"
summary: "Private Function Evaluation (PFE) allows two parties to evaluate a private function held by one party on the other party's private input data. However, since the function is treated as a private input"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Private Function Evaluation (PFE) allows two parties to evaluate a private function held by one party on the other party's private input data. However, since the function is treated as a private input in the standard definition, arbitrary functions can be used, leading to severe practical privacy risks. A malicious function owner could provide a leaky function (e.g., the identity function), thereby undermining data privacy, or discriminate users by providing different functions to different users. In this work, we address these limitations by introducing the notion of authenticated PFE (APFE), which enforces the function owner to use the same or a certified function. This certification is done by a trusted certification authority that verifies that the function satisfies certain criteria, e.g., that it is well-formed, does not leak sensitive information, or is legally compliant. We design, implement, and benchmark the first APFE protocol based on a new MPC-friendly commitment scheme, and provide performance optimizations also for standard (non-authenticated) PFE.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3513) | 2026-12-21
