---
title: "Efficient One-Way Private Set Union Secure Against Malicious Senders from Symmetric-Key Techniques"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3592"
summary: "Private set union (PSU) enables two parties to compute the union of their private sets without revealing the intersection. Securing PSU against a malicious sender in the standard one-way setting remai"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Private set union (PSU) enables two parties to compute the union of their private sets without revealing the intersection. Securing PSU against a malicious sender in the standard one-way setting remains notoriously challenging. Existing constructions rely heavily on expensive public-key operations to extract the sender's effective input and enforce consistency across protocol phases, creating substantial performance bottlenecks. In this paper, we present the first linear (O(n)) one-way PSU protocol secure against a malicious sender that relies exclusively on symmetric-key techniques beyond base oblivious transfers. Instead of enforcing input consistency through heavyweight proofs, our design couples the sender's state across protocol phases. Specifically, we combine an oblivious pseudorandom function (OPRF) with a new enhanced multi-query reverse private membership test (EMQRPMT). Integrating a secret-shared OPRF and an oblivious key-value store further eliminates cuckoo hashing while ensuring that any accepted cross-phase inconsistency either leaves the union unchanged or requires guessing a hidden PRF value. To instantiate the underlying equality checks, we introduce indexed OPRF equality to bind each open-output comparison to its transfer coordinate, alongside a direct authenticated GMW equality protocol for the secret-shared variant that prevents leakage during execution. In a LAN setting, our primary malicious-sender protocol and its semi-honest counterpart achieve 4.5×–12.2× and 8.7×–11.5× speedups over prior protocols, respectively. Over 200 Mbps and 100 Mbps WAN links, the primary protocol still achieves speedups of up to 4.7× and 3.1×.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3592) | 2026-12-23
