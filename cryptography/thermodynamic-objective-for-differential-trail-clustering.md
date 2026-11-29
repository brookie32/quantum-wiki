---
title: "Thermodynamic Objective for Differential Trail Clustering"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3079"
summary: "Differential search seeks input and output differences whose trails have a large combined probability. We develop a thermodynamic approach based on statistical mechanics under the model with independe"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

Differential search seeks input and output differences whose trails have a large combined probability. We develop a thermodynamic approach based on statistical mechanics under the model with independent round keys. For example, trail weights correspond to energies, and the sum of trail probabilities for fixed input and output differences is a partition function. The corresponding free energy balances mean trail weight against entropy and explains how many weaker trails can outweigh a stronger single trail. Minimizing this free energy is equivalent to maximizing the cluster's total probability. We implement this objective using a Markov chain Monte Carlo method that explores several trail configurations, called replicas, with shared input and output differences. The search uses local transition probabilities without computing each candidate's full probability sum at every step; exact summation then certifies differential probability lower bounds. Experiments were conducted on six block ciphers and showed significant improvement especially on SKINNY and Midori. Analyses of trail weights and activity patterns explain how the gains arise: higher-weight trails dominate the analyzed SKINNY clusters, whereas minimum-weight trails dominate those of Midori64. The thermodynamic approach thus guides the discovery of good differentials and explains the different ways in which their trails contribute to the total probability.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3079) | 2026-11-27
