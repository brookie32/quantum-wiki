---
title: "Verbatim: Zero-Knowledge Proofs of Photo Edits for Cameras Already on the Market"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3533"
summary: "Cameras following the Coalition for Content Provenance and Authenticity (C2PA) standard sign each photo at capture by hashing its compressed JPEG bytes with SHA-256. Any later edit, even a crop, break"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Cameras following the Coalition for Content Provenance and Authenticity (C2PA) standard sign each photo at capture by hashing its compressed JPEG bytes with SHA-256. Any later edit, even a crop, breaks this signature. Zero-knowledge edit proofs show that a published photo is a permitted edit of a signed original without revealing the original. Yet prior systems need modified cameras that sign algebraic commitments to raw pixels. We present Verbatim, which proves edits directly from photos signed by unmodified C2PA cameras. In one binary-field zero-knowledge proof, Verbatim recomputes the camera's SHA-256 hash over the hidden JPEG, verifies decompression of the bitstream into hidden frequency blocks or pixels, and checks the edit. Verbatim supports all three C2PA hash layouts and baseline JPEG options. Lossless edits cover crop, redaction, grayscale, and 90°/180°/270° rotation. Pixel edits cover full-frame or cropped 2×/4×/8× downscaling via scaled-IDCT or RGB box filtering, public tone curves for brightness, contrast, levels, or gamma, and requantization. Statistical zero knowledge hides original pixels, cropped regions, and withheld metadata, while 128-bit knowledge soundness holds in the random-oracle model without proximity-gap conjectures. JPEG headers, file lengths, and the signed claim with its SHA-256 digest and certificate remain public, so edits of one capture stay linkable. On 8 EPYC 9755 cores, matching a consumer 8-core CPU, Verbatim proves a 12.5-megapixel (MP) quarter crop in 1.39 s with 4.8 GiB RAM. A half-scale 2× downscale takes 2.85 s and 11.5 GiB. Sub-megabyte proofs of 858–965 KB verify in 0.31–0.45 s. On this crop, Verbatim runs 614–870× faster than SHA-256-accelerated zero-knowledge virtual machines and beats ZK Jolt by 641× with 20× less RAM. On a 30 MP crop, it runs 1,390× faster than TilesProof-MT.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3533) | 2026-12-22
