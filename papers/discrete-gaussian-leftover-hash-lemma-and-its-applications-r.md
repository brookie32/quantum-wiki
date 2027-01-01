---
title: "Discrete-Gaussian Leftover Hash Lemma and its Applications, Revisited"
date: "2026-12-31"
updated: "2027-01-01"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3722"
summary: "Leftover Hash Lemma (LHL) has been widely used in cryptography as a tool for randomness extraction, worst-case to average-case reductions, and trapdoor constructions. Despite being powerful in general"
last_verified: "2027-01-01"
review_by: "2027-04-01"
stale: false
---

Leftover Hash Lemma (LHL) has been widely used in cryptography as a tool for randomness extraction, worst-case to average-case reductions, and trapdoor constructions. Despite being powerful in general, its applications in certain settings need fine-grained analysis since the general bounds on the entropy might be too loose. In this work, we revisit the analysis of a discrete Gaussian-related leftover hash lemma, called the re-randomization theorem, that is used in achieving circuit privacy [Bourse et al. CRYPTO'16] in Fully Homomorphic Encryption (FHE). Through our techniques, we obtain the following results: egin{enumerate} item Towards solving the open problem, calculating tighter min-entropy bounds modulo ideals, mentioned in [Boudgoust et al. EUROCRYPT'26], we present tighter bounds on the min-entropy of discrete Gaussian distributions modulo ideals by presenting a new method to calculate it. This generalizes the theorems in prior arts from spherical Gaussians to non-spherical ones. item By viewing the conditional Gaussian distributions as non-spherical Gaussian distributions and following the "Counting the Ideals" method in [Boudgoust et al. EUROCRYPT'26], we are able to give a better analysis of the re-randomization theorem in cyclotomic rings than previous results [Bourse et al. CIC'26, Steinfeld et al. CCS'24]. This can potentially lead to more flexible parameter choices for achieving circuit privacy in FHE. For large ring degrees, such as 1024, our method can reduce the required Gaussian width by approximately two orders of magnitude. end{enumerate} At the core of our techniques is a general method for calculating tight bounds on the min-entropy of discrete Gaussians modulo sub-lattices which can handle non-spherical Gaussians.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3722) | 2026-12-31
