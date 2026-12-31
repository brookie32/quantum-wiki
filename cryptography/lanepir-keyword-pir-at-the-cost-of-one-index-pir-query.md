---
title: "LanePIR: Keyword PIR at the Cost of One Index PIR Query"
date: "2026-12-31"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3716"
summary: "LanePIR looks up a key with one FrodoPIR or SimplePIR query, on an array measured at about 1.01 cells per key-value pair, with no client map. Keyword private information retrieval (PIR) hides which ke"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

LanePIR looks up a key with one FrodoPIR or SimplePIR query, on an array measured at about 1.01 cells per key-value pair, with no client map. Keyword private information retrieval (PIR) hides which key a client looks up. Known schemes pay with several queries, a larger array or a client map. A SimplePIR query weights the rows of a matrix, and the client recovers the weighted sum in every lane, a block of columns with one cell per row. We prove that the output of one query determines a plain sum of cells, for every database, exactly when they form a rectangle of rows and lanes. LanePIR runs a Ribbon filter in every lane, and the server chooses each key's lane without telling the client, since the answer holds every lane. Of the thirteen keyword PIR schemes that we implement and measure on FrodoPIR and SimplePIR, LanePIR does the least server work and has the lowest measured answer time on each. On SimplePIR it answers in 40.6 ms on 10^6 pairs of 256 B, 14% less time than mathsf{KPIR}^{mathsf{index}} of Hao et al. On FrodoPIR its query is 4.5× shorter than ChalametPIR's, but its answer and hint are 3.6× larger.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3716) | 2026-12-31
