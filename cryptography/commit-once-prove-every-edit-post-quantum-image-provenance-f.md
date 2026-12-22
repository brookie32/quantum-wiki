---
title: "Commit Once, Prove Every Edit: Post-Quantum Image Provenance from Signed Lattice Commitments"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3532"
summary: "Hardware signatures under the Coalition for Content Provenance and Authenticity (C2PA) standard authenticate photos at capture, but routine edits such as cropping, redaction, grayscale conversion, blu"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Hardware signatures under the Coalition for Content Provenance and Authenticity (C2PA) standard authenticate photos at capture, but routine edits such as cropping, redaction, grayscale conversion, blurring, and resizing invalidate those signatures. Existing zero-knowledge provenance systems re-prove a camera hash in a large circuit, need gigabytes of camera RAM, or use pre-quantum elliptic curves. We present Stele, an image-edit provenance system without in-circuit hashing. At capture, the camera's trusted computing base decodes the JPEG into canonical pixels and computes a 2,560 B lattice commitment that is statistically hiding in zero-knowledge mode. The camera signs that digest with FIPS 204 ML-DSA-65. At edit time, an untrusted editor proves the edit by opening that commitment directly, with no hashing inside the proof. Stele relies only on quantum-resistant assumptions: Module-SIS, ML-DSA-65, SHAKE256, and AES. In the classical random-oracle and ideal-cipher models, we prove honest-camera edit unforgeability, weak-opening knowledge soundness, and statistical zero knowledge without Module-LWE. On a 1.104 GHz board matching the four-core Cortex-A35 of Sony's BIONZ XR camera processor under a 512 MiB RAM budget, capture takes 1.46–3.37 s in 95.1–151.7 MiB RAM, or 1.94–4.11 s without AES instructions. JPEG decoding takes 0.21–0.51 s and commitment 1.25–2.86 s. On 8 AMD EPYC 9755 cores with 16 threads on one CCD, Stele proves seven headline 12–30 megapixel (MP) zero-knowledge edits in 0.14–0.72 s and 0.15–0.91 GiB RAM with 286–297 KB proofs. Rotations, 4×/8× downscales, crop compositions, and monotone tone curves take 0.16–1.15 s. At 30 MP on those 8 cores, Stele proves crop and grayscale 577–1,355× faster in 227–263× less RAM than HyperVerITAS, and every headline edit 513–1,938× faster than VerITAS Mode 1's hash bridge.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3532) | 2026-12-22
