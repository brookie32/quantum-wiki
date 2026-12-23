---
title: "Reducing Measurement Overhead for Near-Term Quantum Error Correction Demonstrations"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36532"
summary: "arXiv:2612.36532v1 Announce Type: new Abstract: Repeated syndrome measurements are essential to fault-tolerant quantum error correction (QEC). However, the relatively long measurement durations on sup"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36532v1 Announce Type: new Abstract: Repeated syndrome measurements are essential to fault-tolerant quantum error correction (QEC). However, the relatively long measurement durations on superconducting processors can lead to additional error accumulation on data qubits. This motivates the investigation of simplified QEC circuits that retain repeated parity-check interactions while omitting intermediate measurements and resets. Under matched local Pauli noise, we show that this circuit reduction preserves the terminal data-error distribution and spatial fault-correction radius. For repetition codes, we derive exact logical error probabilities and demonstrate that terminal decoding can outperform optimal decoding with intermediate syndrome records when measurement-induced idle errors are sufficiently large. The circuit reduction also extends to individual Pauli sectors of CSS codes. To facilitate QEC experiments on cloud quantum processors, we develop a QPU--HPC hybrid execution framework and a layout optimization algorithm that combines device calibration data with a geometric penalty to avoid densely folded qubit chains. Experiments on the Rigetti Cepheus-1-108Q processor with a distance-nine repetition code achieve a terminal logical bit-flip error rate of approximately 10^{-5} after executing 144 controlled-Z gates on 17 physical qubits. Our results provide a methodology for near-term QEC demonstrations with reduced measurement overhead while preserving selected error-correction properties.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36532) | 2026-12-23
