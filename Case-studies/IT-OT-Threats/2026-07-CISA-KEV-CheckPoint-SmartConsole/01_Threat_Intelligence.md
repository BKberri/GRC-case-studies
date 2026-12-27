# Threat Intelligence Report — Check Point SmartConsole Authentication Bypass

## CVE Details

| Field | Value |
|---|---|
| **CVE ID (primary)** | CVE-2026-16232 |
| **Related CVEs (same patch cycle)** | CVE-2026-62144 (CVSS 9.3, admin command execution bypass), CVE-2026-62145 (CVSS 7.5, Gaia Portal privilege escalation to root) |
| **Vulnerability Name** | Improper Authentication in Check Point SmartConsole login process |
| **Affected Vendor/Product** | Check Point Security Management / Multi-Domain Security Management (MDSM); versions R77.30, R80, R80.10, R80.20, R80.30, R81, R81.10, R81.20, R82, R82.10 |
| **CVSS Score** | 9.3 (Critical) |
| **Vulnerable Component** | SmartConsole login/authentication process |
| **Date Added to KEV** | 2026-07-22 |
| **CISA Remediation Due Date** | 2026-07-25 (3-day emergency mandate under BOD 26-04) |
| **Exploitation Type** | Authentication bypass — unauthenticated attacker obtains application login token, authenticates with full administrative privileges |

## Executive Overview
Check Point's SmartConsole authenticates administrators to the Management Server that controls security policy for every Security Gateway (firewall) it manages. CVE-2026-16232 allows an unauthenticated remote attacker who can reach the Management Server IP to obtain a valid application login token and use it to gain full administrative access — the ability to modify security policies and configurations across the managed environment. Check Point has confirmed active exploitation against a limited set of customers and released patches on 2026-07-22 alongside two related vulnerabilities discovered in the same review cycle.

## Technical Details
- **CVE ID:** CVE-2026-16232 (CWE-287, Improper Authentication); support reference sk185169
- **CVSS Score and vector:** 9.3 Critical
- **Affected vendor/product/version:** Check Point Security Management and Multi-Domain Security Management, versions R77.30 through R82.10 (full list: R77.30, R80, R80.10, R80.20, R80.30, R81, R81.10, R81.20, R82, R82.10)
- **Vulnerability type:** Authentication bypass in the SmartConsole login process — successful exploitation yields a valid login token without valid credentials, which the attacker then uses for full administrative authentication
- **Exploitation status:** Actively exploited. Check Point VP of Research Lotem Finkelstein confirmed the company is aware of "a small number of customers" being targeted and has notified them directly; the company has not disclosed the nature or discovery date of those attacks
- **Threat actor attribution:** Not publicly attributed
- **MITRE ATT&CK:** T1190 (Exploit Public-Facing Application), T1078 (Valid Accounts — via forged/obtained login token), T1562.001 (Impair Defenses: Disable or Modify Tools — attacker with admin access to security policy can disable inspection/logging)
- **IOCs:** Check Point has published six IP addresses associated with observed exploitation activity: 151.241.99[.]207, 151.241.99[.]233, 158.62.198[.]182, 192.142.10[.]99, 139.28.37[.]250, 194.213.18[.]137
- **CISA remediation due date:** 2026-07-25 (KEV added 2026-07-22; 3-business-day BOD 26-04 emergency mandate)

## Related Vulnerabilities Patched in the Same Cycle
Check Point's 2026-07-22 advisory also patches two related flaws, both requiring the same underlying misconfiguration (management access without Firewall protection or unrestricted Trusted Clients) to exploit:
- **CVE-2026-62144** (CVSS 9.3): Authentication bypass in Security Management/MDSM allowing an unauthenticated remote attacker to execute administrative commands directly on the Management Server, including `run-script` and `exec-command` on the Security Gateway.
- **CVE-2026-62145** (CVSS 7.5): Improper privilege management in the Check Point Gaia Portal allowing an *authenticated* attacker with read-only Gaia Portal privileges to execute commands with root privileges.

## Affected Technology Context
SmartConsole and the Management Server it connects to are not just another managed endpoint — they are the control plane for an organization's entire firewall/security gateway estate. Compromise here means an attacker can silently rewrite security policy (open ports, whitelist attacker infrastructure, disable inspection profiles) across every gateway the console manages, effectively neutralizing the perimeter security architecture the organization believes is protecting it. Exploitation specifically requires the Management Server to be reachable from the internet without IP-based restriction on Trusted Clients (GUI clients) — a configuration choice, not an unavoidable architectural exposure, which makes this both a technical patching action and a configuration-hygiene finding.

## Intelligence Source Links
- Check Point security advisory: https://blog.checkpoint.com/security/security-advisory-action-required-active-exploitation-of-check-point-smartconsole-authentication-bypass-cve-2026-16232/
- Check Point support reference: https://support.checkpoint.com/results/sk/sk185169
- The Hacker News: https://thehackernews.com/2026/07/check-point-patches-exploited.html
- CISA KEV addition: https://www.cisa.gov/news-events/alerts/2026/07/22/cisa-adds-two-known-exploited-vulnerabilities-catalog
- Rapid7: https://www.rapid7.com/blog/post/etr-cve-2026-16232-critical-check-point-smartconsole-authentication-bypass-exploited-in-the-wild/

## Risk Rating
**Critical** — CVSS 9.3, confirmed active exploitation of a firewall management-plane authentication bypass, 3-day federal remediation mandate, and two related critical/high vulnerabilities patched in the same advisory that compound risk in the same misconfiguration scenario.


---

## UPDATE — 2026-11-25: GT13 AI-Driven Exploitation Campaign Confirmed at Scale

What began as Check Point's July 2026 disclosure of exploitation against "a small number of customers" has escalated into a confirmed, broad campaign. Security researchers (GreyNoise, corroborated by Mandiant/Hive Security reporting and covered by The Hacker News, SecurityAffairs, and CSO Online on 2026-11-25) identified a threat cluster designated **GT13** that compromised **24 Check Point Security Management servers across 22 organizations globally**, exploiting this same authentication bypass (CVE-2026-16232), between approximately 2026-10-17 and 2026-11-02 — activity that continued well past the original July disclosure and patch release.

- **Suspected AI-driven tooling:** GreyNoise attributes the campaign's operational pattern (probe cadence, target selection, and exploitation consistency across geographically dispersed targets) to suspected AI-assisted or AI-orchestrated offensive tooling rather than a traditional manual operator — this program's second documented case of this attack class after Storm-3168/JADEPUFFER (2026-09-25, Azure).
- **Post-exploitation actions confirmed:** the actor stole Certificate Authority (CA) material from compromised Management Servers, unloaded (disabled) live firewall policy on affected gateways, and in at least a subset of cases is assessed to retain standing access as of the report date.
- **Attribution confidence:** Moderate — tied to the same CVE, infrastructure fingerprinting, and behavioral pattern across the 22 affected organizations; no nation-state attribution has been publicly asserted.
- **Escalation condition met:** this is new evidence of active, large-scale exploitation of an already-registered CVE (Section 1 escalation criteria) — logged as a register UPDATE (RR-037-REV) rather than a new row, since the CVE ID, vendor, and product are unchanged from the original RR-037 entry.

### Revised Risk Scoring
| Dimension | Original (2026-07-27) | Revised (2026-11-25) | Rationale for Change |
|---|---|---|---|
| Likelihood | 4 (confirmed but scoped to "a small number of customers") | **5 (actively exploited in the wild, broadly)** | GT13 confirms 22 organizations/24 servers compromised, not a small/bounded set |
| Impact | 5 | 5 (unchanged) | Full administrative control over firewall policy remains the ceiling impact |
| Risk Score | 20 | **25** | 5 × 5 |
| Risk Rating | Critical | Critical (unchanged band, now at ceiling) | 20-25 band |

### Additional Intelligence Source Links (2026-11-25 update)
- The Hacker News: https://thehackernews.com/2026/11/hackers-compromise-24-check-point.html
- SecurityAffairs: https://securityaffairs.com/203946/hacking/gt13-ai-assisted-hackers-target-22-organizations-through-check-point-servers.html
- CSO Online: https://www.csoonline.com/article/4253068/check-point-security-management-servers-hit-in-global-cyberattack-campaign.html
- BleepingComputer: https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/
