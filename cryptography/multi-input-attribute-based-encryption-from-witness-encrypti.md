---
title: "Multi-Input Attribute-Based Encryption from Witness Encryption"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3503"
summary: "Witness encryption (WE) and attribute based encryption (ABE) are two of the most fundamental primitives in the domain of encrypted computation. Despite their importance and extensive research, several"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Witness encryption (WE) and attribute based encryption (ABE) are two of the most fundamental primitives in the domain of encrypted computation. Despite their importance and extensive research, several gaps remain in our understanding of these primitives. Previously, WE has been used to construct single input ABE [STOC:GGSW13] and polynomial input ABE with bounded collusions has been used to construct WE [SCN:BJK+18]. The regime in between these two results has remained largely unexplored to the best of our knowledge. Our work aims to fill these gaps. By assuming standard cryptographic primitives, namely a non-interactive witness-indistinguishable (NIWI) proof system with setup and statistically binding commitments, both of which can, for example, be instantiated from Learning With Errors (LWE), we show: 1. Equivalence of Bounded-Collusion Poly-Arity ABE and WE. First, we show that WE can be used to construct multi-input attribute-based encryption with polynomial arity and bounded collusion resistance, achieving very selective security. Since the reverse implication was previously shown by the work of [SCN:BJK+18], this establishes the equivalence of WE and bounded-collusion poly-arity ABE with very selective security. 2. Constant-Arity ABE from WE: Collusion-Resistant & Adaptively Secure. Next, we show that full collusion-resistance and adaptive security can be simultaneously achieved from WE with perfect correctness, at the price of restricting the arity to any constant and additionally assuming lockable obfuscation (which can be constructed from LWE). Previously, WE had been used to construct adaptively secure single input ABE [TCC:WW24] -- we strengthen this result to the constant arity regime. 3. Collusion Resistant Poly-Arity ABE from positional witness encryption (PWE). For collusion resistant, poly-arity ABE we are unable to obtain a construction from plain WE. However, strengthening the assumption from WE to positional witness encryption (PWE), and additionally assuming a somewhere statistically binding (SSB) hash function (both with subexponential security against non-uniform adversaries), we obtain a fully collusion-resistant poly-arity ABE achieving very selective security. Weakening the underlying building block to plain WE or strengthening the resultant security notion to adaptive are fascinating open problems.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3503) | 2026-12-21
