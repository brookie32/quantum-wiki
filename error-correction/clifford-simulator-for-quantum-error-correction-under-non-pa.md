---
title: "Clifford simulator for quantum error correction under non-Pauli device noise"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26838"
summary: "arXiv:2612.26838v1 Announce Type: new Abstract: Quantum error correction workflows face two persistent bottlenecks: a physics gap, where fast Pauli-frame simulators rely on distorting Pauli twirls to "
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26838v1 Announce Type: new Abstract: Quantum error correction workflows face two persistent bottlenecks: a physics gap, where fast Pauli-frame simulators rely on distorting Pauli twirls to approximate realistic non-Pauli device noise, and a fragmentation gap across separate simulators, detector error model (DEM) builders, decoders, and noise-calibration tools. We present exttt{qliff}, a library that compiles a Clifford circuit and its physical noise model once into a unified program. Without twirling, its frame sampler tracks reset branches (amplitude damping), leakage, atom loss, hidden-state correlated noise, and coherent over-rotations up to fourth order, falling back to a stratified quasi-probability tableau sampler for signed-weight channels. The same program drives twirl-free DEM generation with reusable structure across parameter updates, multiple integrated decoders, rare-event estimators, fault analysis and circuit rewriting, and we use it to fit noise models to the shots of devices. On single-threaded benchmarks for a distance-11, 11-round surface-code memory, exttt{qliff} outperforms reference implementations across every stage: frame sampling is 7.3imes faster than exttt{Stim}; matching decoders are up to 2imes faster than exttt{PyMatching}; BP+OSD is 39imes faster than exttt{ldpc}; and A^* search is 35imes faster than exttt{tesseract-decoder}. At distance 7, its fault-distance search is 180imes faster than exttt{Stim}, establishing a unified, high-throughput foundation for realistic fault-tolerance studies.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26838) | 2026-12-17
