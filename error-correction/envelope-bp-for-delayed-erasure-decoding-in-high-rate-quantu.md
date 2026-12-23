---
title: "Envelope-BP for delayed erasure decoding in high-rate quantum LDPC codes"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35183"
summary: "arXiv:2612.35183v1 Announce Type: new Abstract: In neutral-atom quantum processors, the loss of an atom may be detected only at readout, after which the vacant site can be replenished with a fresh ato"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35183v1 Announce Type: new Abstract: In neutral-atom quantum processors, the loss of an atom may be detected only at readout, after which the vacant site can be replenished with a fresh atom initialized in the zero state. This delayed erasure reveals which atom was lost while leaving uncertain which gates it missed. For each possible loss location, the recently proposed Pauli-envelope framework describes the effect of the missed gates through a set of joint detector and logical responses. For rotated surface codes, this framework has yielded decoders that outperform earlier methods when atom loss dominates, but its extension to efficient decoding of general quantum low-density parity-check (qLDPC) codes has remained open. Here we introduce Envelope-BP, a variant of belief propagation (BP) for jointly decoding delayed erasures and ordinary Pauli errors in high-rate qLDPC codes. We augment the factor graph with nodes that encode mutually exclusive responses within a loss window or with constraints that enforce exactly one active candidate per window. In circuit-level simulations of bivariate-bicycle codes using SWAP and Mid-SWAP schedules, retaining the full response distribution within each loss window reduces logical failure relative to independent reweighting across various loss rates. In the pure-loss limit, Mid-SWAP circuits recover the full code distance. In mixed noise, our envelope decoder reduces the effective weight of atom loss by roughly 8.3imes relative to Pauli errors. We further show that the same framework can use joint loss records to improve recovery under correlated two-atom loss. These results make Envelope-BP a promising decoder for delayed erasures in high-rate qLDPC architectures based on neutral atoms.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35183) | 2026-12-22
