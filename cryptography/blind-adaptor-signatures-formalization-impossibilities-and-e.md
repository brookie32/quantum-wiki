---
title: "Blind Adaptor Signatures: Formalization, (Im)possibilities, and Efficient Constructions from Schnorr"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3487"
summary: "Blind Adaptor Signatures (BASig) were introduced by Qin et al. [S&P'23] to enable privacy-preserving payment channels and improve Bitcoin’s scalability. A blind adaptor signature scheme naturally comb"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Blind Adaptor Signatures (BASig) were introduced by Qin et al. [S&P'23] to enable privacy-preserving payment channels and improve Bitcoin’s scalability. A blind adaptor signature scheme naturally combines the functionalities of blind signatures and adaptor signatures. Given a public statement Y, a signer holding the signing secret key and a user holding a message engage in a protocol that outputs a pre-signature to the user. This pre-signature can subsequently be adapted into a valid full signature using a witness y corresponding to Y (adaptability). The resulting signature is required to reveal no information about the witness (witness hiding), or be indistinguishable from a standard signature. Meanwhile, the signer learns nothing about the message during the protocol ((weak) blindness), and can later extract a witness from its internal state and the resulting signature (witness extractability). In this work, we revisit the existing literature on blind adaptor signatures and identify several flaws in the definitions. In particular, we show that the only two existing BASig constructions are either insecure under the weak blindness notion of [S&P'23], or difficult to instantiate in practice ([ePrint/2026/060]). We then undertake a comprehensive study of blind adaptor signatures. - We show an impossibility result that blindness, correct witness extraction, and witness hiding cannot be guaranteed simultaneously. - We further investigate the achievable security notions of BASig by weakening or removing one of the above properties, and propose three generic constructions based on black-box uses of adaptor signatures and/or (partially) blind signatures in each of the settings. - We propose a Schnorr-based BASig scheme BASig_[Schnorr] that achieves blindness and unlinkability (a stronger notion than witness hiding), but no extractability. The scheme outputs standard Schnorr signatures and is highly efficient, making it particularly attractive for Bitcoin-related applications.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3487) | 2026-12-20
