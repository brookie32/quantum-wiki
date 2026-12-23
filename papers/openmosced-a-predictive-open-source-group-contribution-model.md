---
title: "openMOSCED: A Predictive Open-Source Group-Contribution Model for Neutral Molecules and Ionic Liquids"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.34574"
summary: "arXiv:2612.34574v1 Announce Type: new Abstract: We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from th"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34574v1 Announce Type: new Abstract: We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from the SMILES of solute and solvent with a group-contribution version of MOSCED. Solubility-parameter models such as MOSCED have so far treated every IL as a pseudo-component with its own parameters, which cannot be transferred to other combinations of the same ions. Here, we describe an IL as the sum of its ions. Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular compounds, including all universal constants: ion parameters combined by a mixing rule, group contribution for cations and anions, and group contribution for the molecular compounds. With the molecular-solvent data weighted four times, the ion-parameter model describes the systems of the original MOSCED at least as well as the original parameters (mean absolute error in lngamma^infty of 0.126 vs 0.134). Averaging the acidity and basicity of an IL with ion fractions and all other parameters with volume fractions lowers the fit error of the ion-parameter model from 0.164 to 0.155 without additional parameters. Ion parameters fit the IL data almost as well as pseudo-components (0.155 vs 0.135), cation group contribution predicts unseen ILs with an error of 0.348, and the fully group-contribution model with 831 parameters predicts unseen molecules in ILs with an error of 0.302, compared with 1.246 for a solvent-mean reference. For neutral systems outside the training set of GC-MOSCED, our models have about half of its error (0.263 vs 0.510). ILs with unseen anions remain the most difficult case.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.34574) | 2026-12-22
