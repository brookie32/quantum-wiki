---
title: "Hardware-Efficient Recurrent Neural Decoders for Surface Codes: Toward Real-Time FPGA Deployment"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17631"
summary: "arXiv:2612.17631v1 Announce Type: new Abstract: Real-time surface-code quantum error correction requires accurate decoders that operate within the resource and timing constraints of classical hardware"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17631v1 Announce Type: new Abstract: Real-time surface-code quantum error correction requires accurate decoders that operate within the resource and timing constraints of classical hardware. There may be scaling advantages to running decoding algorithms on edge hardware, with the possibility of co-locating in the cryogenics offering even further savings. This motivates studies of efficient decoders that may be translated to hardware. We study neural-network decoders based on gated recurrent units (GRUs) for rotated surface codes at distances d=5,7,9 under simulated circuit-level noise. Across the tested physical error rates of 0.3%, 0.4%, and 0.5%, single-basis Z-memory GRU decoders reduce logical error probabilities by 14.3-41.8% relative to uncorrelated minimum-weight perfect matching (MWPM). At p=0.4%, sharing recurrent layers between X- and Z-memory decoders reduces the total parameter count by 31-50% while retaining an advantage over uncorrelated MWPM in both bases. Distilled student models achieve 3.68-fold and 3.31-fold parameter reductions at d=5 and d=7, respectively, while retaining a decoding advantage over uncorrelated MWPM after quantization. At d=9, mixed-precision quantization preserves the performance of the full teacher with no statistically detectable degradation on the evaluated samples. Correlated MWPM outperforms the joint GRU decoders at d=7 and d=9. FPGA synthesis shows that reducing numerical precision can shift resource usage from digital signal processing (DSP) blocks to lookup tables (LUTs) with comparable inference latency. At d=5, the estimated initiation interval of 5.44 mus at 200 MHz is shorter than the nominal shot duration of 5.5 mus. These findings demonstrate the complementary roles of architectural and numerical compression and motivate the joint optimization of decoding accuracy, model complexity, and hardware efficiency for scalable quantum error correction.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17631) | 2026-12-14
