---
title: "Composable and Quantum-Secure Verifiable Random Functions"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3580"
summary: "Verifiable random functions (VRFs) provide publicly verifiable pseudorandom outputs and are a central tool in applications such as proof-of-stake leader election. However, widely deployed VRFs such as"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Verifiable random functions (VRFs) provide publicly verifiable pseudorandom outputs and are a central tool in applications such as proof-of-stake leader election. However, widely deployed VRFs such as the ECVRF standard rely on discrete-logarithm assumptions that do not withstand quantum adversaries. While significant progress has been made toward post-quantum VRFs, existing constructions do not yet offer the full portfolio of desired security properties: security against quantum adversaries, composability in quantum environments, including unbiasability even when public keys are chosen maliciously. We address this gap by defining composable quantum security for VRFs in the (quantum) constructive-cryptography framework, where we model the case of classical honest parties and explicit quantum adversarial capabilities. We introduce an ideal VRF functionality that provides classical interfaces to honest parties while supporting the superposition queries needed at the adversarial interface, thereby capturing random outputs even under malicious keys. We then construct a generic post-quantum VRF following conceptually the 2Hash paradigm present in ECVRF but with essential modifications: our public keys are derived from KEM encapsulations, a PRF supplies the secret-keyed inner computation, and the outer hashes are modeled as quantum random oracles. Our proof combines quantum CCA security of the KEM, standard post-quantum security of the PRF (under classical oracle queries), and computational adaptive reprogramming in the QROM. Finally, we show how to instantiate the construction from existing primitives, showing that quantum-secure, composable, and unbiasable VRFs are achievable concretely.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3580) | 2026-12-23
