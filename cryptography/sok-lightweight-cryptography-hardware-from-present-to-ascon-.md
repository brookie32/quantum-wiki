---
title: "SoK: Lightweight Cryptography Hardware from PRESENT to Ascon — A Normalized Dataset and Reproducibility Audit"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3519"
summary: "We present LightHW, a normalized, machine-readable benchmark dataset of 1312 published FPGA and ASIC implementation results for lightweight block ciphers and Ascon, extracted with a verbatim quote and"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We present LightHW, a normalized, machine-readable benchmark dataset of 1312 published FPGA and ASIC implementation results for lightweight block ciphers and Ascon, extracted with a verbatim quote and page for every value from 289 of the 587 papers that a logged systematic search included, together with a tool that turns any slice of the dataset into a ready LaTeX comparison table with BibTeX. Every comparison stays within one ASIC node bucket or one FPGA device family, and Ascon is compared only with Ascon. A reproducibility audit of the 152 papers with full text finds that 38.2% name the synthesis tool and its version, 1.3% state the timing constraint, 11.2% say which test vectors they checked and 4.6% link their code. The extracted rows miss more than they add, so these shares understate reporting: read by hand, a random sample of 20 of them gives 45.0%, 30.0%, 15.0% and 10.0%. We re-synthesize 34 open designs in one pinned open flow; the published Nangate45 areas of the cores that have them, all from one paper that used an older version of the same open tools, lie at 0.87 to 1.05 times ours, a check of stability across open-tool versions rather than of vendor tools. A large language model screened and extracted the data under a frozen, logged protocol, and a blind human check of a random sample of 20 papers agreed with the extraction on 84.1% of the lines it checked; we expect 20.1% of the unchecked values used in comparisons to be wrong, and the dataset marks which values were checked. From the gaps we derive LIGHTREP, a one-page reporting checklist for lightweight-cipher and Ascon hardware results.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3519) | 2026-12-21
