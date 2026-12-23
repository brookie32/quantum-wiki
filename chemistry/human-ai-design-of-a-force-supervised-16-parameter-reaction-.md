---
title: "Human-AI design of a force-supervised 16-parameter reaction density functional"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "chemistry"
tags: [chemistry, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.33414"
summary: "arXiv:2612.33414v1 Announce Type: new Abstract: In quantum chemistry, machine-learning potentials and neural exchange-correlation functionals rely on massive parameterizations at the expense of transp"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33414v1 Announce Type: new Abstract: In quantum chemistry, machine-learning potentials and neural exchange-correlation functionals rely on massive parameterizations at the expense of transparency, yet remain vulnerable to barrier outliers, open-shell convergence failures, or gas-phase transition-state ordering inversions. Here we show that a language-model agent, given explicit physical constraints and five brief milestone prompts, drives analytical formulation, failure diagnosis, and parameter compression to yield GQC-Rxn-3c: a self-consistent Kohn-Sham composite functional with 16 fitted exact rational parameters and no neural layers inside the SCF cycle. Trained jointly on reaction energies and coupled-cluster path forces via implicit adjoint differentiation, the model underwent three diagnostic redesign cycles--two cutting free parameters (20->17->16)--while force supervision cuts held-out path-force errors by ~40% over matched energy-only refits. Trained on 10 main-group elements and supporting 72 (H-La, Hf-Rn), GQC-Rxn-3c reaches 1.82 kcal/mol MAE on held-out BH9 barriers at 5.1-7.5x single-GPU speedups over triple-zeta omegaB97M-V and Skala-1.1 on a 45-atom molecule, matching triple-zeta accuracy on zero-metal-training closed-shell organometallics (1.54-1.98 kcal/mol on MOBH28/MOR41). On hundred-atom open-shell Ni(III) catalysts, it achieves 100% convergence (including in continuum solvent, capturing a dielectric sign reversal inaccessible to vacuum MLIPs) and matches composite gas-phase DFT diastereomeric ordering on all 9/9 fixed-geometry pairs. On 160 post-freeze prospective barriers (158 converged), it records 3.47 kcal/mol MAE--ahead of r^2SCAN-3c yet behind triple-zeta hybrids (within uncertainty of omegaB97X-3c and MACE-OMOL-0)--exposing delocalization and polar-bonding limits while showing how constrained human-AI discovery can compress rather than inflate physical theories.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.33414) | 2026-12-22
