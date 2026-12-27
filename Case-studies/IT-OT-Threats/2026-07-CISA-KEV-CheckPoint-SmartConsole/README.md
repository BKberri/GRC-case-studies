# Case Study: Check Point SmartConsole Authentication Bypass — Full Firewall Management Takeover (CVE-2026-16232)

**Category:** IT-OT-Threats
**Source:** CISA KEV
**CVE ID:** CVE-2026-16232 (primary, KEV-listed); related patched CVE-2026-62144, CVE-2026-62145
**KEV Added:** 2026-07-22 | **Federal Due Date:** 2026-07-25 (BOD 26-04, 3-day emergency mandate)
**Risk Rating:** Critical
**Bundle Date:** 2026-07-27 | **Updated:** 2026-11-25 (GT13 campaign escalation — see below)

## Summary
Check Point's SmartConsole — the administrative console for its Security Management and Multi-Domain Security Management (MDSM) products, which govern firewall policy for the underlying Security Gateways — carries an authentication bypass (CVE-2026-16232, CVSS 9.3) in its login process. An unauthenticated remote attacker can obtain an application login token and use it to authenticate with full administrative privileges, gaining the ability to modify security policy and configuration across every gateway managed by that console. Check Point confirmed active exploitation against "a small number of customers" and released the July 22 Jumbo hotfix alongside patches for two related vulnerabilities (CVE-2026-62144, CVSS 9.3, allowing direct execution of administrative commands including `run-script`/`exec-command` on the Security Gateway; and CVE-2026-62145, CVSS 7.5, a Gaia Portal privilege escalation to root). CISA added CVE-2026-16232 to the KEV catalog on 2026-07-22.

## Why This Matters Beyond the CVE
A compromised SmartConsole is not a single-system compromise — it is compromise of the control plane for every firewall and security gateway that console administers. An attacker with full administrative access to security policy can silently open firewall rules, disable logging/inspection, or redirect traffic — actions that are themselves security-control failures, not just a foothold. Exploitation is confirmed to require the Management Server to be exposed directly to the internet without IP restriction on Trusted Clients — a specific, identifiable, and remediable misconfiguration rather than an unavoidable architectural flaw.

## Artifact Index
| File | Description |
|---|---|
| 01_Threat_Intelligence.md | Full technical threat intelligence report |
| 02_Risk_Assessment.md | Risk scoring and control gap analysis |
| 03_BIA.md | Business impact analysis |
| 04_Control_Mapping.md | Framework control mapping |
| 05_Executive_Summary.md | Board/CISO-level summary |
| 06_POAM_Remediation.md | Plan of Action & Milestones |

## Key Facts
- **CVE/Advisory ID:** CVE-2026-16232 (sk185169); related: CVE-2026-62144 (sk185152), CVE-2026-62145 (sk185153)
- **CVSS Score:** 9.3 Critical (CVE-2026-16232 and CVE-2026-62144); 7.5 High (CVE-2026-62145)
- **Affected Technology:** Check Point Security Management / Multi-Domain Security Management, versions R77.30, R80, R80.10, R80.20, R80.30, R81, R81.10, R81.20, R82, R82.10
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited at scale — UPDATED 2026-11-25: GT13 campaign confirmed 24 Check Point Management servers compromised across 22 organizations (suspected AI-driven tooling, GreyNoise attribution), activity window ~2026-10-17 to 2026-11-02. Risk score revised from 20 to 25 (register row RR-037-REV). CVE-2026-62144/62145 patched preventively, no confirmed independent exploitation reported.
- **CISA Due Date:** 2026-07-25 (BOD 26-04 emergency mandate)

## Related Cases
None at initial publication (2026-07-27). UPDATE 2026-11-25: see GT13 campaign escalation in 01_Threat_Intelligence.md and 05_Executive_Summary.md; register row RR-037-REV records the revised Likelihood/Risk Score. This program's second documented suspected-AI-driven attack campaign after Storm-3168/JADEPUFFER (2026-09-25, Azure).
