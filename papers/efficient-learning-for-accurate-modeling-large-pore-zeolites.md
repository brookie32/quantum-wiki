---
title: "Efficient learning for accurate modeling large pore zeolites and the response to temperature and pressure"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-physics-chem-ph]
url: "https://arxiv.org/abs/2612.35239"
summary: "arXiv:2612.35239v1 Announce Type: cross Abstract: Machine-learning potentials for zeolites are usually trained by enumerating many frameworks near ambient pressure, so that the compressibility of each"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35239v1 Announce Type: cross Abstract: Machine-learning potentials for zeolites are usually trained by enumerating many frameworks near ambient pressure, so that the compressibility of each framework has to be inferred from the differences between frameworks. We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZF (ZEO-5), and four dense polymorphs, relaxed between -0.4 and 1.5 GPa and sampled by molecular dynamics at fixed cell and at constant pressure, with energies, forces and stresses at the r^2SCAN+rVV10 level. Fine-tuning MACE-MatPES-r^2SCAN on these 26,507 configurations, eleven times fewer than the training data of the specialised DeePMD potential, gives MACE-SiO_2. On a DFT benchmark of 941 relaxed states of 199 frameworks at five pressures, MACE-SiO_2 reproduces the excess energies with respect to alpha-quartz with a mean absolute error of 1.0 meV/atom and the cell volumes within 1.6%, against 9.2 meV/atom and 2.8% for DeePMD and 45.8 meV/atom and 6.3% for the universal PBE potential MACE-MP-0, which places half of the zeolites below quartz. MACE-SiO_2 is as accurate on the 173 frameworks absent from its training set as on those it was trained on, and its errors grow only moderately under compression. The pressure sampling also carries over to collective responses: the model follows the internal relaxation that softens AFI, reproduces the enthalpy difference between the open and collapsed forms of RHO (0.3 meV/atom from 0.2 to 1.1 GPa; crossing at 0.20 against 0.28 GPa) and of PWN, the framework of PST-29, absent from training, and predicts, as DFT does, negative linear compressibility along the channels of the 18MR/3MR zeolite JU-87 (+0.56% against +0.58%), for which DeePMD predicts contraction.

**Source:** [arXiv physics.chem-ph](https://arxiv.org/abs/2612.35239) | 2026-12-22
