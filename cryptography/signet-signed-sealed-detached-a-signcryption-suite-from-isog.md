---
title: "SIGNET: Signed, Sealed, Detached — A Signcryption Suite from Isogenies"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3500"
summary: "Signcryption with detachable signatures lets the receiver of an encrypted message extract an ordinary signature of the sender and show it to anyone, while the ciphertext itself reveals neither party. "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Signcryption with detachable signatures lets the receiver of an encrypted message extract an ordinary signature of the sender and show it to anyone, while the ciphertext itself reveals neither party. We present SIGNET, a suite of such schemes from isogenies, built on the 4-dimensional variant of SQIsign and on the non-interactive key exchange MIKE. Its central idea is a masked commitment: the commitment of the signature is the end of a short walk from the ephemeral key of the encryption, so it is never transmitted. At NIST level I a ciphertext is 173 bytes longer than its message and the sender's key, 53 bytes less than signing and then encrypting with the same components, and the detached signature is a plain 128-byte signature. SIGNET-Unlinkable lets a sender deny a ciphertext, in a weak form, but not a signed message; SIGNET-Binding makes whole ciphertexts unforgeable, at the same ciphertext size and with a 144-byte detached signature. Both extend to several receivers with one signature and 189 + 32N bytes of overhead for N receivers, and to senders known by an identity. We prove message privacy, anonymity and the unforgeability of signatures and ciphertexts in the random oracle model, in the models of Libert's thesis and of the literature on several receivers. Unforgeability rests on a new hardness assumption, with bounds in which some parameters have heuristic values, and the authentication of ciphertexts in SIGNET-Unlinkable on one more assumption. We also specify a third scheme, SIGNET-Compact, with 145 bytes of overhead, and sketch its security.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3500) | 2026-12-21
