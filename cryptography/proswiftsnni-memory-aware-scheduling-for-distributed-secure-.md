---
title: "ProSwiftSNNI: Memory-Aware Scheduling for Distributed Secure Neural Network Inference under Network Constraints"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3347"
summary: "Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weight"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weights to the Client. Function Secret Sharing (FSS)-based SNNI frameworks use single-use cryptographic assets that a trusted Dealer generates during an offline preprocessing phase. Each request consumes one cryptographic asset during the online inference phase. In distributed SNNI, the Dealer and the Server run on separate nodes. Each request therefore requires cross-node staging. The Dealer generates a cryptographic asset and delivers the corresponding cryptographic keys to the Server and the Client. Generating cryptographic assets ahead of demand reduces staging delays but requires sufficient storage capacity. Existing schedulers, such as SwiftSNNI, assume that the Dealer and the Server are co-located on a single machine. They do not account for cross-node delivery time and storage constraints. We present ProSwiftSNNI, the first memory-aware scheduler for concurrent SNNI in distributed settings that treats cross-node staging of cryptographic assets as a serving-scheduling problem. It runs the underlying SNNI protocol without modification. ProSwiftSNNI serves requests using a reserve of pre-generated cryptographic assets to avoid on-demand generation on reserve-hits. It also coordinates cryptographic asset generation, its cross-node delivery, and online inference phase under storage and memory constraints. We evaluate ProSwiftSNNI on a multi-node testbed across LAN, WiFi, 5G, and WAN. Compared with the MS-SHARK baseline, ProSwiftSNNI reduces average turnaround time by up to 10.5× and increases throughput by up to 2.6×. It achieves a reserve-hit rate of 45–67% and reduces peak memory usage by up to 28.5%.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3347) | 2026-12-13
