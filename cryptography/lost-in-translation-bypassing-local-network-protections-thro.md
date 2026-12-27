---
title: "Lost in Translation: Bypassing Local Network Protections through NAT64"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3638"
summary: "Web browsers implement the Local Network Access (LNA) protec- tion mechanism to prevent public websites from accessing resources on a user’s local network: requests to private IPv4 addresses are ei- t"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Web browsers implement the Local Network Access (LNA) protec- tion mechanism to prevent public websites from accessing resources on a user’s local network: requests to private IPv4 addresses are ei- ther blocked or require the user’s permission. In this paper, we find a vulnerability in browser LNA implementations that allows public websites to bypass these restrictions in IPv6-only networks em- ploying NAT64. In such networks, clients reach IPv4 hosts through NAT64, which encodes IPv4 destinations in the IPv6 address space using a NAT64 prefix (forming NAT64 addresses). Browsers classify NAT64 addresses as public even when the encoded IPv4 addresses are private. This allows public websites to access local hosts with- out the user’s permission. We evaluate six popular browsers (e.g., Firefox, Chrome, and Edge) across Windows, Linux, macOS, and Android, and find that all six are vulnerable. We further demon- strate that a malicious website can discover live hosts, identify open TCP ports on these hosts, and trigger actions such as printing on a local network printer. By combining this vulnerability with DNS rebinding, an attacker can also retrieve responses from local web services and log in to a home router using known or default cre- dentials. We find that existing defenses, such as DNS caching in browsers and DNS rebinding protection in resolvers, do not reliably prevent these attacks. DNS64 resolvers provide synthetic AAAA records for private IPv4 addresses, while rebinding protections that filter private A records return AAAA records containing NAT64 addresses for the same destinations. We confirm these findings through experiments with widely used DNS resolver software and public DNS64 services, and in IPv6-only networks using RIPE Atlas. We discuss countermeasures and have reported the vulnerability to the Chromium and Mozilla security teams.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3638) | 2026-12-25
