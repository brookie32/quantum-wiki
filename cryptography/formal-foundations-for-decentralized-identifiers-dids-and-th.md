---
title: "Formal Foundations for Decentralized Identifiers (DIDs) and the Trust Spanning Protocol"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3322"
summary: "We initiate a formal security analysis of the Trust Spanning Protocol (TSP), a protocol for authenticated and confidential messaging between parties using different identifier systems, without requiri"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We initiate a formal security analysis of the Trust Spanning Protocol (TSP), a protocol for authenticated and confidential messaging between parties using different identifier systems, without requiring a common identity provider. An identifier system binds persistent identifiers to cryptographic keys and specifies how these bindings are verified and updated. In TSP, the keys bound to an identifier may change during execution under rules specified by its identifier scheme. The resulting security guarantees therefore depend on the identifier schemes chosen by the parties. Our contributions are threefold: 1. We introduce security definitions for identifier schemes and analyze the decentralized identifier (DID) methods did:key, did:peer, did:scid, and did:webvh within this framework. 2. We define an ideal messaging functionality that captures the authentication and confidentiality guarantees described above, additionally allowing key updates and adaptive key exposure for parties using different identifier schemes. The functionality captures how security degrades under key exposure: exposing a receiver’s keys compromises confidentiality but does not allow forging messages from an uncompromised sender. 3. We prove that TSP’s confidential direct mode, in which messages are encrypted for the receiver and signed by the sender, realizes this functionality. We further establish conditions for non-repudiation, under which a third party can use the sender’s identifier history to verify the attribution of a signed message to that sender. Our framework separates the guarantees of the message protocol from those of the participating identifier systems. It allows security to be analyzed for parties with different identifier guarantees and identifies which communication guarantees are strengthened by the choice of identifier scheme.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3322) | 2026-12-11
