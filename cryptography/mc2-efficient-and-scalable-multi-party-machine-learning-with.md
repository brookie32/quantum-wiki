---
title: "MC2: Efficient and Scalable Multi-Party Machine Learning with Modulus Conversion and Mixed-Bitwidth Computation"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3304"
summary: "Secure multi-party computation (MPC) is a promising approach for privacy-preserving machine learning (PPML). Recent Shamir-based protocols improve the scalability of PPML in the honest-majority settin"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Secure multi-party computation (MPC) is a promising approach for privacy-preserving machine learning (PPML). Recent Shamir-based protocols improve the scalability of PPML in the honest-majority setting, but still incur high online runtime and communication costs on large-scale convolutional neural networks (CNNs) due to expensive nonlinear layers. In this paper, we present MC2, an online-efficient and scalable Shamir-based PPML framework with semi-honest security in the honest-majority setting. MC2 reduces the cost of nonlinear layers through mixed-bitwidth computation, both across layers and within layers. Across layers, it evaluates linear layers over a high-bitwidth field and nonlinear layers over a low-bitwidth field. Within nonlinear layers, it evaluates bitwise comparison over a smaller auxiliary field. To convert secret shares between prime fields, MC2 presents a one-round modulus conversion protocol for Shamir secret sharing. MC2 further selects bitwidths for each CNN operator through range analysis and profiling. As a result, MC2 outperforms the prior scalable secure inference protocol (USENIX Security'2024) in both online runtime and communication cost. For instance, for VGG16 on ImageNet, MC2 achieves 2.1--4.1imes and 2.4--4.8imes speedups in online runtime under LAN and WAN settings, respectively, while reducing online communication by 9.6--9.8imes.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3304) | 2026-12-11
