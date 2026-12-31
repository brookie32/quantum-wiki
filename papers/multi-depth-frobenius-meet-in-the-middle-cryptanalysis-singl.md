---
title: "Multi-Depth Frobenius Meet-in-the-Middle Cryptanalysis: Single-Key Recovery on 11-Round AES-192 and Full-Round AES-256"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3697"
summary: "In the single-key setting without weak-key or related-key assumptions, the fastest known attacks on full-round AES-192 (12 rounds) and AES-256 (14 rounds) have remained the biclique attacks of Bogdano"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

In the single-key setting without weak-key or related-key assumptions, the fastest known attacks on full-round AES-192 (12 rounds) and AES-256 (14 rounds) have remained the biclique attacks of Bogdanov, Khovratovich, and Rechberger (ASIACRYPT 2011) at time 2^{189.74} and 2^{254.40}. Recent meet-in-the-middle (MITM) works—from triangulated search (Zhao et al., CRYPTO 2025) to leaf-level Frobenius coset linearization (Qin and Dong, 2026, preprint)—reached 10-round AES-192 (2^{184.63}) and 13-round AES-256 (2^{250.21}), alongside full-round free-key compression-function pseudo-preimages. Yet single-layer leaf linearization cannot penetrate an outer nonlinear S-box to decouple upstream active bytes, exceeding degree-of-freedom capacity at 11-round AES-192 and 14-round AES-256, while free-key trails do not apply to standard fixed-padding Preneel–Govaerts–Vandewalle (PGV) MMO and MP hashing on AES-192/256. We introduce a multi-depth Frobenius MITM framework on directed S-box trees. Guided by a universal F_2-Jacobian rank capacity criterion, conditioning an outer S-box on the 15 cosets of H_{17} subset F_{2^8}^* turns it into an exact F_2-linear map distributing across upstream S-boxes, while inner-to-outer cascaded lookups prune false hits at zero inner S-box cost. Pairing this with backward leaf-tree pruning on 11-round AES-192, and partial-evaluation forward caching with two-stage splice-and-cut root tables on 14-round AES-256, gives the first structural single-key attacks without weak-key assumptions on 11-round AES-192 (2^{189.08} at 63.2% success; 2^{189.66} at 86.5%) and full-round AES-256 (2^{251.5}ext{–}2^{252.5} at 63.2%; 2^{252.5}ext{–}2^{253.5} lt 2^{254.40} at 86.5%), plus 256-byte-memory 9-round fixed-padding PGV preimage attacks on AES-256-MP/MMO (2^{125.11}/2^{125.26}), 9-round AES-192-MMO/MP (2^{126.01}) via F_2 prefix-sum cancellation, and improved reduced-round bounds.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3697) | 2026-12-30
