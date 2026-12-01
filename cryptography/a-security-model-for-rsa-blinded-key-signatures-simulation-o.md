---
title: "A Security Model for RSA Blinded-Key Signatures: Simulation, owner-key protection, and preservation of the underlying RSA problems"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3115"
summary: "Blinded-key signatures give a mobile agent a delegated signing exponent while the owner retains its long-term private key. We give a security model for the published RSA construction that permits adap"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

Blinded-key signatures give a mobile agent a delegated signing exponent while the owner retains its long-term private key. We give a security model for the published RSA construction that permits adaptive delegation and exposure of delegated keys. The model assumes an honest, non-colluding notary, and confidential, authenticated registration of each blinding factor. We construct a public simulator for the delegation interaction and bound its statistical error despite the hidden RSA totient. The resulting reduction establishes owner-key protection against polynomial-time adversaries under a factoring assumption for a fixed RSA key generator. We give explicit sampling losses and a conventional proof of polynomial computational overhead. A separate reduction compares owner-signature forgery with the same problem for the unchanged underlying RSA scheme. This comparison does not make raw RSA unforgeable. The analysis retains the original integer message domain. Lean checks support the algebraic and probability arguments.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3115) | 2026-11-29
