---
title: "Backdoor in Debian Linux"
date: "2026-12-28"
updated: "2026-12-28"
source: "agent"
category: "cryptography"
tags: [cryptography, schneier-on-security]
url: "https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html"
summary: "Google just discovered a backdoor in Debian Linux: During an audit of Debian packages, we discovered a backdoor in anacron affecting versions 2.3-46 through 2.3-53. This backdoor allows an attacker to"
last_verified: "2026-12-28"
review_by: "2027-03-28"
stale: false
---

Google just discovered a backdoor in Debian Linux: During an audit of Debian packages, we discovered a backdoor in anacron affecting versions 2.3-46 through 2.3-53. This backdoor allows an attacker to run a 4KB payload matching a specific sha256 hash as root. The specific payload is unknown, but presumably is a stager that runs additional code. This backdoor was added in https://salsa.debian.org/debian/anacron/-/commit/2ae4c0027845700e4ac8a9031c1804a0b318c8eb to fix https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1120956, a bug reported by the author of the commit. The bug fix adds support for checking the hashes of anacron files, but hides a backdoor in the new code...

**Source:** [Schneier on Security](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html) | 2026-12-28
