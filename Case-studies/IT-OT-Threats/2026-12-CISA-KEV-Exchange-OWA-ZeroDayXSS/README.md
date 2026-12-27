# 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS
**Date:** 2026-12-07 | **Source:** Proofpoint (discovery); Microsoft MSRC; CISA KEV (added 2026-12-08) | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Microsoft Exchange Server Outlook Web Access (OWA) contains an unpatched cross-site scripting vulnerability (CVE-2026-145693, CVSS 9.3) that is under active exploitation. An unauthenticated attacker sends a specially crafted email to a target mailbox; if the recipient opens it in OWA and certain interaction conditions are met, attacker-controlled JavaScript executes in the victim's browser session, letting the attacker read or send mail as that user. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-12-08 with a federal remediation due date of 2026-12-10 — a deadline that has already passed as of this report. No permanent patch exists: December 2026 Patch Tuesday (2026-12-08) did not ship a fix, and Microsoft has given no release date. The only available remediation is an emergency mitigation, not a patch.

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
- **CVE/Advisory ID:** CVE-2026-145693 (CISA KEV, added 2026-12-08)
- **CVSS Score:** 9.3 — Critical
- **Affected Technology:** On-premises Microsoft Exchange Server — Subscription Edition (SE, at any update level) and Exchange 2016/2019 (out of support; Microsoft states these "should be considered permanently vulnerable"); Exchange Online is not affected
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited; CISA KEV-listed 2026-12-08; discovered/reported by Proofpoint researcher Gregory Lesnewich
- **CISA Remediation Due Date:** 2026-12-10 (FCEB agencies) — **already passed as of this report**
- **Patch Status:** No permanent patch. December 2026 Patch Tuesday (2026-12-08) shipped fixes for other Exchange CVEs but not this one; only an emergency mitigation is available

## Related Cases
This is the second consecutive week this program has logged a KEV entry for a core enterprise messaging/collaboration platform with no permanent vendor fix at time of logging (cf. RR-176, Rejetto HFS, logged 2026-12-07 — also unpatched by design rather than by delay). Organizations running on-premises Exchange remain a standing high-priority watch category for this program given Exchange's history as a preferred initial-access target (ProxyLogon/ProxyShell precedent).
