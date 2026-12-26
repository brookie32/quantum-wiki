---
title: "Silent Convolution: Maliciously Secure Convolution Triples over Z_{2^k} from PCGs"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3613"
summary: "The practical deployment of Privacy-Preserving Machine Learning (PPML) relies on the efficient secure computation of core primitives underlying modern neural networks. The convolution operation serves"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

The practical deployment of Privacy-Preserving Machine Learning (PPML) relies on the efficient secure computation of core primitives underlying modern neural networks. The convolution operation serves as a fundamental building block of neural networks such as CNNs, RNNs and Transformers. We present Silent Convolution, the first protocol to use pseudorandom correlation generators (PCGs) for maliciously secure generation of convolution triples over Z_{2^k}. Our vector oblivious product evaluation (VOPE) protocol gives two parties additive shares of the tensor product of two pseudorandom vectors over Z_{2^{k+s}}, where s is the statistical security parameter. By exploiting the shift-invariant structure of convolution, we show that an entire convolution can be realized using only a single tensor product per channel followed by local permutations, reducing the number of tensor products by a factor of (2rho+1)^2 compared with generic matrix multiplication triples, where 2rho+1 is the kernel dimension. This key insight enables the reuse of seeds across all kernel positions, dramatically reducing preprocessing costs. We implement our protocol and benchmark it on ResNet-50 with two parties and one thread per party. For the 17 non-1imes 1 convolution layers, we compare the total offline cost of generating convolution triples with that of generating matrix multiplication triples using the same PCGs. For k=64, our protocol achieves a 1.95imes speedup in the LAN setting and a 3.34imes speedup in the WAN setting while reducing communication by a factor of 7.78.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3613) | 2026-12-24
