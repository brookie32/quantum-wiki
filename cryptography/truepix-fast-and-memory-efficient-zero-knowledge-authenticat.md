---
title: "TruePix: Fast and Memory-Efficient Zero-Knowledge Authentication for Images and Videos"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3575"
summary: "The rapid advancement of AI-generated content and deepfake technologies has severely eroded trust in the authenticity of digital images and videos. Zero-knowledge proofs (ZKPs) offer a promising crypt"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

The rapid advancement of AI-generated content and deepfake technologies has severely eroded trust in the authenticity of digital images and videos. Zero-knowledge proofs (ZKPs) offer a promising cryptographic foundation for verifiable image editing, enabling public validation of provenance and permissible transformations without disclosing sensitive content. Recent ZKP-based authentication schemes have made considerable strides, progressively supporting verifiable editing even on high-resolution images. However, existing ZKP schemes often suffer from high proof-generation latency and massive memory overhead, making them impractical for time-sensitive domains like time-critical journalism, high-volume newsroom pipelines, and forensic investigations. In these contexts, throughput is the primary bottleneck, while proof size remains a secondary concern, as verification is typically a one-time event reserved for archival or dispute resolution. This paper introduces TruePix, an authentication system optimized for latency-sensitive and memory-constrained environments. TruePix adopts a commit-then-sign paradigm and achieves high efficiency by tightly integrating the GKR argument system with the QuickSilver proof framework. This architecture eliminates the need for costly in-circuit hashing and consistency proofs. By leveraging the signer's trusted execution environment to non-interactively generate VOLE correlations, TruePix achieves publicly verifiable, post-quantum secure proofs without the need for interactive preprocessing. Experimental results demonstrate that on consumer hardware, TruePix generates proofs for common editing operations, such as grayscale conversion, cropping, and color inversion, on an SD-resolution frame in 1.4 seconds, with verification under 1 second and peak prover memory usage of about 141 MB. These results demonstrate a significant improvement in computational efficiency over existing state-of-the-art ZKP frameworks, making TruePix well-suited for latency-sensitive and throughput-intensive settings.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3575) | 2026-12-23
