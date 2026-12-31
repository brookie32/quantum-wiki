---
title: "{Recovering RSA Private Keys Given Their XOR (Or a Fraction of the Bits of Their XOR)"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3665"
summary: "Heninger and Shacham's algorithm (2009) for recovering an RSA private key given a fraction of its bits at random can be adapted to recover two RSA private keys given (a degraded representation of) the"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Heninger and Shacham's algorithm (2009) for recovering an RSA private key given a fraction of its bits at random can be adapted to recover two RSA private keys given (a degraded representation of) their xor. This can be applied to recovering keys from certain private key storage formats, such Netscape's NET format, when a passphrase is reused.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3665) | 2026-12-30
