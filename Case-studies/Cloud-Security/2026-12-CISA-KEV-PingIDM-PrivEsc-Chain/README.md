# 2026-12-CISA-KEV-PingIDM-PrivEsc-Chain
**Date:** 2026-12-04 | **Source:** Ping Identity Security Advisory PingIDM-SECADV202607; CISA KEV (added 2026-12-04) | **Category:** Cloud-Security (Identity & Access Management) | **Risk Rating:** Critical

## Summary
PingIDM, Ping Identity's identity-management platform (versions 7.0.0 through 8.1.1), contains two critical, chainable vulnerabilities that together allow a lower-privileged authenticated user to reach full server-level code execution. CVE-2026-80326 (CWE-281, Improper Preservation of Permissions) lets a low-privileged user bypass field-level access controls through managed-object copying to obtain elevated privileges. CVE-2026-80325 (CWE-732, Incorrect Permission Assignment for Critical Resource) then lets an authenticated user — now potentially privilege-escalated via the first flaw — use policy object validation to execute arbitrary scripts on the IDM server. Both CVEs were added to the CISA Known Exploited Vulnerabilities catalog on 2026-12-04, with an FCEB remediation deadline of 2026-12-07. Because PingIDM is itself an identity-management platform, this is a direct, high-priority finding against this program's standing flag for anything affecting IAM governance: a compromise here does not just expose one application — it exposes the system of record for identity and access decisions across every application PingIDM governs.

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
- **CVE/Advisory ID:** CVE-2026-80325 and CVE-2026-80326 (CISA KEV, both added 2026-12-04; Ping Identity Advisory PingIDM-SECADV202607)
- **CVSS Scores:** CVE-2026-80325: 9.9 (CVSS 3.1, Scope Changed) / 9.3 (CVSS 4.0) — Critical. CVE-2026-80326: 8.8 (CVSS 3.1) / 9.3 (CVSS 4.0) — High/Critical
- **Affected Technology:** Ping Identity PingIDM, versions 7.0.0–8.1.1 (multiple release lines); new installs of 8.1.2, 8.0.3, and 7.5.4 are unaffected by default, but upgrading existing deployments to these versions requires a configuration update to be protected
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited; CISA KEV-listed 2026-12-04 for both CVEs
- **CISA Remediation Due Date:** 2026-12-07 (FCEB agencies)

## Related Cases
This is this program's highest-priority finding category by its own standing triage rule (IAM governance platforms). It is logged as a combined two-CVE chain following the same convention this program has applied to other multi-CVE vendor advisories affecting a single product (cf. the Zammad session-fixation-to-RCE chain and the Mitel MiCollab AWV five-CVE chain), since the two flaws are most meaningfully assessed together as an escalation path rather than as independent findings.
