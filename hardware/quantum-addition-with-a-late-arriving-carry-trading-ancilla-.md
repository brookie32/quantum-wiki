---
title: "Quantum Addition with a Late-Arriving Carry: Trading Ancilla Width for Online T-Depth"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36363"
summary: "arXiv:2612.36363v1 Announce Type: new Abstract: The depth of a quantum addition circuit describes the work from input to output, but it does not distinguish gates that must wait for a carry from those"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36363v1 Announce Type: new Abstract: The depth of a quantum addition circuit describes the work from input to output, but it does not distinguish gates that must wait for a carry from those that can run while the carry is being produced. We study this distinction for a full adder that preserves both operands. Our first result is an exact five-wire circuit: one clean work qubit allows all four T/T{ag} gates to run before the carry arrives. A parity measurement and conditional Clifford correction then complete the addition without revealing the carry. Our second result is a matching width distinction. For the same binary input and output interface, no four-wire circuit can finish with Clifford gates and Pauli measurements alone; we give a four-wire circuit that needs just one online T layer. The five wire design does not reduce the total T count: compared with a serial direct schedule, it increases the mean CNOT count from 8 to 11 and the total depth from 14 to 15 or 16 layers. We derive the readout and feedback threshold below which it finishes sooner, and prove that cascading the cells yields coherent ripple addition with one feedback stage per bit.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36363) | 2026-12-23
