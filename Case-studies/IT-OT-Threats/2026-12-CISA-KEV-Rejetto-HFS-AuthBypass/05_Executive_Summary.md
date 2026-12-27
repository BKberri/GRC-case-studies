# Executive Summary
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass

**Bottom line:** A widely used free file-sharing server (Rejetto HFS) has a critical flaw that lets an outside attacker, with no login credentials, take full administrative control and run their own code on the server. The federal government has confirmed active exploitation and ordered agencies to patch within three days. Separately, researchers found attackers using hijacked HFS servers as a relay to break into 22 other organizations' security-management systems.

**What happened:** The software generated its login "session" tokens using a weak, predictable method. An attacker can watch a few login attempts, figure out the pattern, and forge a fake administrator login — no password needed.

**Why it matters:** Any internet-reachable instance of this software is a trivial target until patched, and we have confirmed evidence that compromised instances are being used as a launching pad to attack other organizations' infrastructure, not just the file server itself.

**What we're doing:** Identifying and patching every HFS instance in our environment this week, prioritizing any that are internet-exposed. Treating this as an emergency patch, not a routine one, given the active exploitation and the three-day federal deadline.

**Recommended action:** Patch to the latest version (3.2.1) immediately, or take internet-facing instances offline until patched. Review server logs and network activity for signs of prior compromise before assuming the system is clean.
