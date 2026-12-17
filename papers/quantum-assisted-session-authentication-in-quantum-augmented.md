---
title: "Quantum-Assisted Session Authentication in Quantum-Augmented Networks"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25737"
summary: "arXiv:2612.25737v1 Announce Type: new Abstract: Quantum communication protocols are commonly studied for key distribution, secure direct communication, quantum signatures, and identity authentication."
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25737v1 Announce Type: new Abstract: Quantum communication protocols are commonly studied for key distribution, secure direct communication, quantum signatures, and identity authentication. Just as classical networks rely on session tokens, quantum-augmented networks will need lightweight session-layer mechanisms that provide freshness, transcript binding, replay resistance, and confirmation that two parties derived the same session material. This paper introduces the Quantum Secret Session Token (QSST) framework for this intermediate layer. QSST takes quantum-derived raw bit-strings and applies information reconciliation, error verification, privacy amplification with a two-universal hash family, and MAC-based confirmation. The result is a transcript-bound session token and directional confirmation keys. The construction is a wrapper around an underlying quantum entropy-generation primitive. We show that if the quantum phase and reconciliation procedure produce a reconciled string with sufficient smooth conditional min-entropy after public leakage, then QSST extracts session material that is close to uniform from the adversary's perspective. The probability that both parties accept unequal session material is at most 2^(-{nu}), where {nu} is the verification-hash length. We analyze token secrecy using the quantum leftover hash lemma and transcript binding under MAC unforgeability. For sequential sessions, we bound the probability that a receiver accepts a previously recorded tag, assuming its verification key is close to uniform and independent of the adversary's view before confirmation. The secrecy guarantee requires an independently established bound on the entropy remaining after public disclosures. The Ping-Pong and three-stage exchanges illustrate how two protocols can supply the raw bits.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25737) | 2026-12-17
