---
title: "mathsf{LEAK}^{3}: On Structural Leakages in Private   Circuit-III Trojan-Resilient Reverse Firewall"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3609"
summary: "Defending against hardware Trojans introduced during fabrication is a central challenge in outsourced semiconductor supply chains. Private Circuits III (PC-III, CCS'16) transforms arbitrary circuits i"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Defending against hardware Trojans introduced during fabrication is a central challenge in outsourced semiconductor supply chains. Private Circuits III (PC-III, CCS'16) transforms arbitrary circuits into Trojan-resilient ones by distributing computation across untrusted mini-circuits coordinated by a trusted master circuit that applies majority voting to ensure correctness. Building on PC-III, TERRA (ESORICS'25) instantiates the first Trojan-resilient reverse firewall, designed to prevent a compromised machine from leaking secret information through protocol transcripts in applications such as coin-tossing and oblivious transfer. We show that PC-III is vulnerable to structural leakage under a stronger adversarial model. Adversarially fabricated mini-circuits can establish a covert channel by biasing intermediate computations, enabling them to collaboratively reconstruct secret internal state while preserving correct outputs and evading detection by the master circuit. Importantly, the attack requires no coordination during fabrication. Instead, we develop a lightweight runtime handshake that allows adversarial mini-circuits to identify one another and dynamically activate the covert channel. Once reconstructed, the secret can be fully exfiltrated from the chip. To achieve this, the mini-circuits deliberately encode the secret into their physical signatures through redundant computation, modulating power and electromagnetic emissions over TrustZone's shared physical rails. An external adversary observing these emissions can recover the secret without access to the protocol transcript. This attack exposes a gap in TERRA's security guarantee, which considers only transcript-based leakage and does not account for a physically composed adversary. We instantiate a concrete attack against TERRA's reverse firewall in this extended model and show that it applies more broadly to circuits compiled using PC-III. We further propose two countermeasures: master-side aggregation and master-verified authenticated shares. Composed, they restore security when at most two roles of a sub-circuit are corrupted and detect a fully corrupted sub-circuit, with moderate overhead at the trusted master. Our results highlight a fundamental gap between theoretical models of Trojan resilience and implementation-level threats, motivating stronger adversarial models for Trojan-resilient cryptographic systems.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3609) | 2026-12-24
