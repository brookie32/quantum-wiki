---
title: "Nonce-Respecting Forgeries on extsf{COLM}_0"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3525"
summary: "Authenticated encryption schemes designed for defense in depth aim to preserve confidentiality and integrity even under operational pitfalls such as nonce misuse. mathsf{COLM} was selected into the fi"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Authenticated encryption schemes designed for defense in depth aim to preserve confidentiality and integrity even under operational pitfalls such as nonce misuse. mathsf{COLM} was selected into the final portfolio of the CAESAR competition and formally specified in the Journal of Cryptology 2024 with two recommended modes: the primary single-tag mode mathsf{COLM}_0 and the intermediate-tag mode mathsf{COLM}_{127}, claiming 64-bit integrity for both. Prior cryptanalysis of mathsf{COLM}_0 either required 2^{64} birthday-bound encryption queries or relied on unverified decryption (mathsf{INText{-}RUP}) queries outside its security model (Datta et al., ToSC 2017). Consequently, its integrity in the standard encryption-only (mathsf{INText{-}CTXT}) model remains intact. In this paper, we show that mathsf{COLM}_0 fails to achieve its claimed integrity against a standard nonce-respecting, encryption-only adversary. mathsf{COLM}_0's input masking is independent of the nonce, while its decryption checksum cancels intermediate plaintext changes. As a result, encrypting two full-block messages with a shared prefix under distinct nonces and fixed associated data induces a linear chaining-state difference that can be canceled during decryption via the defining polynomial of F_{2^{128}} by splicing a few ciphertext blocks. Building on this observation, we construct two deterministic two-query forgery families on mathsf{COLM}_0 using only encryption queries. This attack also readily extends to chosen-ciphertext (CCA) plaintext recovery in specific scenarios. Furthermore, we show why mathsf{COLM}_{127} resists same-position two-query splicing, discuss lightweight mode-level mitigations, and experimentally verify our mathsf{COLM}_0 forgeries across the official implementations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3525) | 2026-12-22
