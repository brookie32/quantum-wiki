---
title: "Threshold Signatures with Pre-Constrained Private Accountability and Non-Frameability: Definitions and Constructions"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3326"
summary: "Prior threshold signature schemes can be mainly divided into two types: fully private and accountable. Boneh and Komlo (CRYPTO 2022) present the first scheme that achieves accountability and privacy s"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Prior threshold signature schemes can be mainly divided into two types: fully private and accountable. Boneh and Komlo (CRYPTO 2022) present the first scheme that achieves accountability and privacy simultaneously. Their solution introduces a special entity, the tracer, to ensure private accountability. However, the reliance on such a powerful and highly trusted tracer raises new security concerns, as its tracing capabilities could be misused or compromised. To mitigate these concerns, we propose a new primitive called the pre-constrained, threshold, accountable, and private signature (PC-TAPS). PC-TAPS not only reconciles accountability and privacy but also restricts the tracer’s power, allowing it to trace only signatures corresponding to pre-constrained messages. Moreover, even if the tracer acts maliciously, it cannot frame honest signers. We formalize a general framework for constructing PC-TAPS using pre-constrained encryption and multisignature schemes. In addition, we present an efficient instantiation of PC-TAPS for a particular constraint family (namely, the set constraint family) based on a novel set pre-constrained encryption scheme, which may be of independent interest.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3326) | 2026-12-12
