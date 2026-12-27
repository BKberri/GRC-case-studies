# Executive Summary
## 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain

**Bottom line:** Two flaws in the console we (or our managed-service provider) use to administer backup infrastructure are being actively exploited by ransomware-linked attackers. This matters more than a typical vulnerability: attackers target backup systems specifically to disable our recovery option before deploying ransomware.

**What happened:** Veeam patched both flaws in August. We flagged this as an emerging risk two weeks ago based on independent researcher confirmation of active exploitation; this week, the federal government's official exploited-vulnerabilities list confirmed it and set a hard 3-day fix deadline.

**Why it matters:** This console manages backup agents across every system (or every client, if an MSP manages this for us) it covers. A single compromised console can expose backup infrastructure broadly, not just one system — and it's exactly the kind of target ransomware actors go after first, specifically to prevent us from recovering without paying.

**What we're doing:** Confirming every instance of this software — including any run on our behalf by a managed-service provider — is updated past August's fix, and checking backup logs for signs this was already used against us before we patch.

**What we need from leadership:** If we use a managed-service provider for backups, we need written confirmation from them, not an assumption, that their systems are patched — and support for treating this as urgent given the ransomware connection.
