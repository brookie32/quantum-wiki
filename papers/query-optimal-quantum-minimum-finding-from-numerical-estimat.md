---
title: "Query-Optimal Quantum Minimum Finding from Numerical Estimators"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2611.26606"
summary: "arXiv:2611.26606v2 Announce Type: replace Abstract: This paper proposes a quantum minimum-finding algorithm that uses a coherent numerical estimator directly, avoiding the logarithmic factor in query "
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2611.26606v2 Announce Type: replace Abstract: This paper proposes a quantum minimum-finding algorithm that uses a coherent numerical estimator directly, avoiding the logarithmic factor in query complexity that arises from amplifying its confidence before the search. If the estimator is arepsilon-accurate with probability at least 2/3 on each of N labels, then O(sqrt N) queries to the estimator suffice to find a 2arepsilon-optimal label at constant confidence. The query bound and the additive-error constant are separately worst-case optimal. More generally, suppose a preparation assigns probability mass at least p to objective values at most a, where p is a known lower bound. Without knowing a or the prepared distribution, the proposed algorithm returns a candidate and an estimate v such that, jointly with constant probability, v is arepsilon-accurate for the candidate and vle a+arepsilon. The algorithm uses O(p^{-1/2}) queries to each of the preparation and estimator oracles in the worst case, and the selected candidate can be retained as a quantum state. For preparation width s_P and estimator workspace width w, it requires O(s_P+w+loglog(4/p)) qubits, independently of the requested confidence. Applications give worst-case optimal Theta(sqrt N/eta) queries for selecting an eta-optimal bounded expectation, and guided ground-energy estimation using O(omega^{-1}) preparations and O((omegaeta)^{-1}) elementary controlled-evolution queries at constant confidence, where omega is a lower bound on the guiding state's ground-space amplitude overlap.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2611.26606) | 2026-12-07
