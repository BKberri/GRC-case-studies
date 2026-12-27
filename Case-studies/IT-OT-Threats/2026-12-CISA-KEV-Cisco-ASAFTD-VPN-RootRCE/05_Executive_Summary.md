# Executive Summary
## 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE

**Bottom line:** A maximum-severity flaw (10.0 out of 10) in our perimeter firewall/VPN platform lets an attacker with no credentials take full root-level control of the device — and attackers have been doing exactly that since November. There is no workaround; only patching closes the gap, and the federal government has given a 3-day fix-it deadline.

**What happened:** Cisco quietly fixed this flaw in a routine software update back in September, without flagging it as a security fix. Cisco only realized in November — while investigating customer support cases — that attackers had already found and were actively exploiting the same flaw. The official vulnerability record and public warning weren't issued until December 16.

**Why it matters:** This is our network perimeter. An attacker who takes root control of the firewall can see and manipulate all traffic passing through it, open new access paths, and disable the very logging we'd rely on to detect them. Any device still on the old software is a live target today, not a theoretical risk.

**What we're doing:** Checking every firewall's actual software version against the fixed builds — not just checking whether we "patched this CVE," since the real fix predates the CVE by three months. Any device not already current gets patched immediately; if a device can't be patched right away, we disable remote VPN access on it until it can be.

**What we need from leadership:** Approval for an emergency, out-of-cycle patch window for perimeter firewalls this week, ahead of normal change-management timelines, given the 3-day federal deadline and confirmed active exploitation.
