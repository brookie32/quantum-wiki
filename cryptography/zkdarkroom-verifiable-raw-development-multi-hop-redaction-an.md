---
title: "zkDarkroom: Verifiable RAW Development, Multi-Hop Redaction, and Lossy Delivery for Photojournalism"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3561"
summary: "Documentary photojournalism moves images through four stages: 14-bit Bayer RAW capture, nonlinear development, multi-party redaction, and lossy baseline JPEG delivery to browsers. Current signing stan"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Documentary photojournalism moves images through four stages: 14-bit Bayer RAW capture, nonlinear development, multi-party redaction, and lossy baseline JPEG delivery to browsers. Current signing standards keep closed in-camera image signal processors (ISPs) and re-signing editors or content delivery networks in the trusted computing base. No existing zero-knowledge proof system covers all four stages. We present zkDarkroom, a lattice proof system under post-quantum assumptions for multi-hop photojournalism, proven in the classical random oracle and ideal-cipher models. Before the ISP runs, the camera streams a lattice commitment to the raw samples and signs it with ML-DSA-65. The journalist proves deterministic RAW development by fusing linear color processing into one filter, checking the nonlinear tone curve via a lookup table, and converting pixels into quantized discrete cosine transform (DCT) blocks. Later editors crop, redact, or recompress those DCT blocks while hiding earlier images under blinded commitments without in-circuit hashing. For a three-hop chain, the publisher folds earlier proofs into its final stage, outputting one randomized response. Because the final JPEG is public, the verifier decodes its Huffman bitstream directly and checks exact quantization bounds for every DCT coefficient. At 30 MP, capture takes 2.06 s on a four-core Cortex-A35 board matching Sony's BIONZ XR control-core class. On eight Zen 5 server cores, headline three-hop proving with a Hop 2 quarter crop (7.56 MP output; full-frame redaction also evaluated) takes 6.24 s on AVX2 or 4.31 s on AVX-512 within 1.50 GiB RAM, emitting a 775.6 KB proof. Single-thread verification takes 1.43 s on AVX2, 0.81 s on AVX-512, and 8.41 s in Zen 5 Chromium WebAssembly, or 3.63 s on eight workers (laptop and smartphone browser results in Section 8).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3561) | 2026-12-23
