---
title: "Generic Post-Quantum Anamorphic Signatures: Private, Broadcast, and Threshold Channels from Multi-Round Proofs"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3103"
summary: "An anamorphic signature scheme lets a signer embed a secret payload inside a signature on an ordinary message, so that a receiver holding a double key recovers the hidden data while a central authorit"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

An anamorphic signature scheme lets a signer embed a secret payload inside a signature on an ordinary message, so that a receiver holding a double key recovers the hidden data while a central authority (henceforth the dictator) holding the signing key cannot detect it. No existing construction is at once generic and able to carry the anamorphic message in a single signature: those that embed in one signature are tailored to a specific scheme, while the generic one spreads the message over several. We give a generic private anamorphic signature from (2k + 1)-message public-coin proof systems satisfying a small set of structural and zero-knowledge properties, all of which we show are preserved by Fiat–Shamir. We obtain it using keyed erasure encoding: a keyed relative of pseudorandom error-correcting codes built from one-way functions, that we introduce in this work, which may be of independent interest. We instantiate the framework with MPC-in-the-Head, taking the cut-and-choose variant of the Katz–Kolesnikov–Wang framework as the concrete target. The instantiation relies only on one-way functions in the random oracle model, hence is plausibly post-quantum, and its channel is close to optimal: the ratio between the anamorphic message and the signature carrying it tends to 1 with a verification key of constant size. We then lift the framework to two multi-recipient settings: – We introduce multi-channel broadcast anamorphic signatures, the signature counterpart of anamorphic broadcast encryption, in which one signature allows for ell disjoint covert channels at once. – We construct anamorphic secret sharing signatures in which a single signature carries all N shares of a t-out-of-N secret, instead of one signature per share as in prior work.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3103) | 2026-11-28
