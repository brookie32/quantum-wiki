---
title: "Low-latency surface-code decoding on an FPGA with local sparse matching and neural network fallback"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35166"
summary: "arXiv:2612.35166v1 Announce Type: new Abstract: Quantum error correction with mid-circuit feedback requires decoders that are both fast and accurate. We present a hybrid surface-code decoder in which "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35166v1 Announce Type: new Abstract: Quantum error correction with mid-circuit feedback requires decoders that are both fast and accurate. We present a hybrid surface-code decoder in which a simple local sparse matcher resolves most syndromes and a compact neural network decodes the rest. The network receives the matcher's intermediate state, which allows much smaller networks to approach the accuracy of minimum-weight perfect matching (MWPM) on the hardest records: at code distance d=7, a network with 0.8 million parameters is more accurate than detector-only networks with up to 251 million. On a field-programmable gate array (FPGA) at physical noise strength p=0.001, the decoder reaches mean latencies of 9-59ns for d=3,5,7. This is 1.7-4.5imes lower than SpinalHelios on the same device and an estimated 4.7-18imes lower than Micro Blossom, with a logical error probability close to that of MWPM.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35166) | 2026-12-22
