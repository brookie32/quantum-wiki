---
title: "RPDA: Local Parameter Reorganization and Output Recovery for Evaluating Representation Fingerprints"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3583"
summary: "Model provenance auditing uses fingerprints to identify models derived from a source. Fingerprints based on intermediate activations must remain useful after the model changes. Evaluating this robustn"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Model provenance auditing uses fingerprints to identify models derived from a source. Fingerprints based on intermediate activations must remain useful after the model changes. Evaluating this robustness requires considering both fingerprint changes and the cost to model outputs. We propose the Representation-Path Decoupling Attack (RPDA), which combines local parameter reorganization with output recovery. RPDA mixes and attenuates attention parameters in adjacent Transformer blocks. It then trains selected parameters to match the source output distribution, without directly matching intermediate activations. The deployed architecture and parameter count remain unchanged. Our main GPT-2 experiments use a fixed-layer representation fingerprint and track output deviation across transformation and recovery stages. The results show that outputs can partly recover while representations remain different from the source. Component comparisons and downstream tasks expose the accompanying trade-offs. A separate Pythia-410M evaluation shows that the response to recovery varies across models and fingerprint measurements. A fingerprint based on weight spectra also retains strong source similarity. RPDA thus provides a concrete way to study the robustness of representation fingerprints while distinguishing changes in one signal from the loss of all provenance evidence.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3583) | 2026-12-23
