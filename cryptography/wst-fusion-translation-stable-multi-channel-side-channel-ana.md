---
title: "WST-Fusion: Translation-Stable Multi-Channel Side-Channel Analysis"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3684"
summary: "In side-channel analysis (SCA), multi-channel fusion is commonly motivated by the assumption that combining electromagnetic (EM) emanations and power consumption yields more information than a single "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

In side-channel analysis (SCA), multi-channel fusion is commonly motivated by the assumption that combining electromagnetic (EM) emanations and power consumption yields more information than a single channel. In practice, however, that assumption does not always hold: adding another channel in the time domain can degrade the attack performance, because a relative path delay and an unbalanced signal-to-noise ratio (SNR) can leave the sum with a lower SNR than the stronger channel alone. Linear time–frequency preprocessors, including the discrete wavelet transform, do not remove the inter-channel differences before combination. In this work, we propose WST-Fusion, a multi-channel fusion attack that uses the wavelet scattering transform (WST) with a non-profiled correlation power analysis distinguisher. We consider two fusion levels: data-level fusion combines the EM and power traces and then applies WST, and feature-level fusion applies WST to each channel and then combines the scattering coefficients. Both levels use addition, multiplication, and overlay, where overlay is a per-trace z-score followed by addition. A dual-leakage test G and a pair of fusion-level SNR factors ΘD, ΘF on a calibration prefix decide whether to fuse and whether to combine in the time domain or on scattering coefficients. On nine AES datasets, including public SPERO and three Boolean-masked implementations, compared to the best single channel, WST-Fusion reduces the measurements to disclosure by a factor of 1.8×–4.0× unprotected and 1.3× masked when fusion is selected.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3684) | 2026-12-30
