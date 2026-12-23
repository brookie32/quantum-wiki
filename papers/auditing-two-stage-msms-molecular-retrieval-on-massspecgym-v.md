---
title: "Auditing two-stage MS/MS molecular retrieval on MassSpecGym v1.5: Reranking gains, candidate priors and spectrum dependence"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2611.28096"
summary: "arXiv:2611.28096v2 Announce Type: replace Abstract: Molecular identification from tandem mass spectra (MS/MS) requires distinguishing candidate structures from their product-ion spectra. This is chall"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2611.28096v2 Announce Type: replace Abstract: Molecular identification from tandem mass spectra (MS/MS) requires distinguishing candidate structures from their product-ion spectra. This is challenging because structurally distinct molecules, including same-formula isomers, often produce overlapping fragment-ion and neutral-loss masses. Higher rank-1 retrieval accuracy therefore need not show improved structural discrimination from fragmentation evidence: it may also reflect candidate-set composition, precursor-mass cues, and replicate spectra. We audited these effects on the official MassSpecGym v1.5 split (17,556 test spectra) with a data-safe DreaMS encoder. Coupling a composite-fingerprint ensemble with a candidate-conditioned reranker over spectrum-molecule scores and fragment/neutral-loss mass hypotheses raised Recall@1 (R@1) from 21.01% to 31.05% within a fixed shortlist. Adduct/mass-matched wrong spectra cut R@1 by 9.0 points, confirming spectral sensitivity, yet substantial accuracy persisted with a training-mean spectrum and precursor mass remained influential. Mass-feasibility features beat score-and-coverage controls (+2.52 points on top-5), but did not separate same-formula candidates of equal peak coverage; learned peak-fragment similarity likewise did not beat constant coverage. Errors clustered by molecule (Stage 1 intraclass correlation 0.74), molecule-balanced weighting altered comparisons, and removing close training neighbors lowered Stage 1 R@20 from 91.0% to 62.0% vs. random removal for well-covered molecules. These results show that mass-compatible fragment explanations improve candidate ranking without establishing structure-discriminative fragmentation learning. Advancing MS/MS retrieval beyond mass-compatibility filtering requires differentiating candidates sharing feasible peak explanations, evaluated across reachability, prior-controlled spectrum dependence, and molecule-level generalization.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2611.28096) | 2026-12-22
