---
title: "zk-Rx: Privacy-Preserving e-Prescription Redemption with Patient Binding and Refill Enforcement"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3314"
summary: "Electronic prescription systems have become integral to modern healthcare, yet prescription redemption continues to expose sensitive medical information. Existing systems largely rely on access contro"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Electronic prescription systems have become integral to modern healthcare, yet prescription redemption continues to expose sensitive medical information. Existing systems largely rely on access control, allowing pharmacies and prescription services to observe patients’ medication histories and prescribing physicians. Prior cryptographic approaches provide only partial protection, often requiring disclosure of prescription attributes, external ledgers for dispensing control, or offering no mechanism to prevent repeated redemption. We present zk-Rx, a privacy-preserving e-prescription redemption protocol that combines patient authorization, prescription validity, and refill enforcement within a single zero-knowledge proof. A patient proves that a prescription was issued by an authorized physician, is bound to the rightful holder, remains valid, and permits the requested redemption, without revealing the patient’s identity, prescriber, expiration date, or remaining refill allowance. The pharmacy learns only the information necessary for dispensing. At the core of zk-Rx, a patient-bound prescription commitment and slot-specific nullifiers enable bounded, single-use redemptions without requiring a blockchain. The protocol additionally allows patients to audit their redemption history. We formalize the redemption relation and its security properties, and implement zk-Rx independently using Circom/Groth16 and Noir/UltraHonk to validate the consistency of its cryptographic constraints. We evaluate both implementations across server-class and resource-constrained ARM64 platforms. Our results demonstrate proof generation below 1.5 s without circuit-specific trusted setup using UltraHonk, with proof sizes of 14.6 KB for UltraHonk and 128 bytes for Groth16.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3314) | 2026-12-11
