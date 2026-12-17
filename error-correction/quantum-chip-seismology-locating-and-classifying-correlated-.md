---
title: "Quantum chip seismology: Locating and classifying correlated errors from error-correction syndromes"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.09243"
summary: "arXiv:2612.09243v2 Announce Type: replace Abstract: Quantum error correction suppresses independent errors exponentially, so rare correlated events set its error floor. High-energy impacts raise the e"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.09243v2 Announce Type: replace Abstract: Quantum error correction suppresses independent errors exponentially, so rare correlated events set its error floor. High-energy impacts raise the error rates of many qubits at once, and faulty qubits, such as ones that leak or couple to a defect, produce errors that recur for many cycles. Such events are usually studied with monitor qubits, on-chip resonators or external particle detectors, and syndromes have been used to detect simulated impacts and estimate their center. We show that the syndromes a running code already measures form a sensor array for its own chip, much as a network of seismometers locates an earthquake. A likelihood inversion of the syndromes jointly estimates each event's position, onset, strength and footprint, and a classifier separates impacts from faults of single qubits. In circuit-level simulation the locator locates impacts to about 1-1.4 qubit spacings, and injections into real data validate the classifier. Applied to public data from two generations of Google processors, the syndromes show that extended error bursts are about 210 times rarer per cycle in a Willow distance-29 repetition code than in the 2022 codes. When counting only bursts that raise at least half of a patch's checks by 0.035 per cycle, such bursts are at least 45 times rarer on a 105-qubit Willow chip. Four outlier qubits cause 78% of the single-qubit faults on that chip. In the distance-29 code, the syndromes isolate the population of correlated events, about one per hour, that has been implicated in its error floor. Beyond their known sub-millisecond decay and spatial grouping, the syndromes localize three of the six largest events and show that the events appear in both the syndromes and raw outcomes as symmetric measurement errors, consistent with impacts that shift qubit frequencies. Error correction can thus double as a continuous diagnostic of the chip it runs on.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.09243) | 2026-12-17
