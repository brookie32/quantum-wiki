---
title: "Constant-Time Bitsliced ARIA on ARM Cortex-M4"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3675"
summary: "ARIA is the Korean block cipher standard (KS X 1213-1, RFC 5794) and is specified for TLS and SRTP. The ARIA software we know of for ARM Cortex-M uses table lookups indexed by secret data, which can l"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

ARIA is the Korean block cipher standard (KS X 1213-1, RFC 5794) and is specified for TLS and SRTP. The ARIA software we know of for ARM Cortex-M uses table lookups indexed by secret data, which can leak through the memory system. We present, to our knowledge, the first constant-time ARIA software for the Cortex-M4. The design is a bitsliced representation for eight blocks in which each register holds bytes of a single S-box type. The four S-boxes then become four circuits that share the non-linear part of an AES-type inversion core, with their affine maps merged into its linear layers, so no lane needs a correction; the diffusion layer collects bytes across registers with the SEL instruction. We implemented and measured two layouts, this one and one that keeps the four bytes of a 32-bit word in a register as table implementations do; the grouped layout needs a third fewer cycles for the S-layer and 59% less core code, and is also faster overall. Two- and four-block cores process the blocks that do not fill an 8-block call, and the blocks of several messages can share one call. The key schedule and decryption are constant-time too and reuse these cores. On an STM32L4R5 board we measure 111.5, 129.1 and 146.8 cycles/byte for ARIA-128, -192 and -256 encryption of eight blocks, the same for decryption, 9.0k–10.1k cycles for the encryption key setup of this core, and 115.2 cycles/byte for ARIA-128 in CTR mode on 1 KB messages.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3675) | 2026-12-30
