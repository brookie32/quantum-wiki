---
title: "Structure-Preserving Signatures on Equivalence Classes from Standard Assumptions via Trapdoor Testing"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3514"
summary: "Structure-preserving signatures on equivalence classes (SPS-EQ) sign vectors of group elements while allowing anyone to jointly randomize a message and its signature within the same projective equival"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Structure-preserving signatures on equivalence classes (SPS-EQ) sign vectors of group elements while allowing anyone to jointly randomize a message and its signature within the same projective equivalence class. Despite their numerous applications, establishing their security under standard assumptions remains a fundamental open problem. A significant obstacle is that deciding class membership is as hard as DDH, rendering the unforgeability experiment non-falsifiable. Bauer, Fuchsbauer and Regen (PKC'24) established an impossibility result for a class of reductions in the absence of trusted setup and subsequently (ASIACRYPT'24) identified a gap in the unforgeability proofs of the two existing CRS-based constructions from standard assumptions of Khalili, Slamanig and Dakhilalian (ASIACRYPT'19) and Connolly, Lafourcade and Perez-Kempner (PKC'22). In this work, we show that the CRS model, which lies outside the scope of the impossibility result, provides a means of overcoming the underlying non-falsifiability barrier. Our key idea is trapdoor class testability, which enables security reductions to efficiently decide class membership while preserving class-hiding against parties without the trapdoor. We realize this property using extractable Groth-Sahai commitments to the G_2 twin of a distinguished message component, together with a publicly adaptable proof of consistency. This requires only four additional group elements per message and, if necessary, one additional message component. Moreover, we demonstrate that class testability alone does not suffice to establish the security of the existing CRS-based constructions, as we uncover several additional issues in their schemes and security analyses beyond the proof gap identified at ASIACRYPT'24. To address these issues, we develop a symmetric malleable OR-proof, a revised core lemma, and a new computational proof strategy. Combining these techniques with trapdoor class testability, we obtain the first provably EUF-CMA-secure SPS-EQ scheme in the CRS model under a standard assumption (SXDH), as well as a more efficient variant when additionally assuming extKerMDH.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3514) | 2026-12-21
