---
title: "Reed: Post-Quantum-Secure Byzantine Consensus via Coded Authentication"
date: "2026-12-26"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3640"
summary: "Post-quantum signatures can make quorum certificates expensive to transmit. QUASI is a recently introduced family of post-quantum aggregate signature protocols operating in a newly conceived regime: w"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Post-quantum signatures can make quorum certificates expensive to transmit. QUASI is a recently introduced family of post-quantum aggregate signature protocols operating in a newly conceived regime: when honest parties already agree on a statement, each party authenticates only a few symbols of its encoding. We introduce Reed, a Byzantine fault-tolerant state machine replication protocol that adapts QUASI and integrates it into consensus voting. Reed overcomes two challenges in bringing QUASI into consensus. First, it removes the assumption that all honest parties sign the same message, preventing conflicting certificates even when a faulty leader sends different blocks to different parties. Second, it ensures decision validity even when a certificate misrepresents all of its honest contributors. With n=3f+s+1 parties, where 0leq sleq f counts the parties beyond the standard 3f+1 threshold, Reed tolerates f Byzantine faults under partial synchrony. We prove a tight resilience bound for deterministic coded voting. When each vote authenticates one field symbol of an r-symbol digest and quorums have size n-f, guaranteeing a unique certified digest under split votes requires ngeq 3f+r. Reed attains this bound with Reed--Solomon codes. Its certificates also provide public accountability: two distinct signed proposals in one view prove leader equivocation, and two vote certificates for distinct digests in one view identify at least f+1 double voters. Given an authenticated roster of hash-based verification keys, Reed produces transferable certificates over reliable channels without sender authentication and uses O(n^2) messages per view. In the good case after GST, when an honest leader can immediately extend the previous view's certified block and honest parties hold that block and are ready to vote, Reed is optimistically responsive. All honest parties commit within 3elta of proposal multicast, where elta is the maximum actual message delay. For f=s=33, a 100-vote certificate carries 18.75 KiB of signature material, compared with 104.7 KiB for 100 full-digest Winternitz votes using the same chain parameters.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3640) | 2026-12-26
