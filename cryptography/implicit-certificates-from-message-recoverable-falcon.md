---
title: "Implicit Certificates from Message-Recoverable FALCON"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3607"
summary: "Post-quantum digital signatures can introduce substantial communication overhead when deployed in conventional public-key infrastructure, particularly for resource-constrained devices. A significant p"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Post-quantum digital signatures can introduce substantial communication overhead when deployed in conventional public-key infrastructure, particularly for resource-constrained devices. A significant portion of this overhead comes from explicit certificates, which transmit both a user's verification key and a certificate authority signature. To address this issue, we propose MRext{-F{small ALCON}}, a message-recoverable variant of F{small ALCON}, and use it to construct a compact post-quantum implicit certificate. MRext{-F{small ALCON}} enables message recovery while requiring only minimal modifications to the original F{small ALCON} signing and verification structure. By treating the user's verification key as the recoverable message, our implicit certificate avoids transmitting the verification key explicitly. For the F{small ALCONext{-}512} and F{small ALCONext{-}1024} parameter sets, the resulting certificates reduce the transmitted cryptographic material by approximately 15.4% and 15.9%, respectively, compared with their explicit counterparts. We prove the unforgeability of MRext{-F{small ALCON}} via reductions to F{small ALCON}^{+} in the (quantum) random-oracle model, and further establish the unforgeability of the resulting implicit certificate system. These results provide a compact and provably secure approach to F{small ALCON}-based post-quantum certification for resource-constrained environments.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3607) | 2026-12-24
