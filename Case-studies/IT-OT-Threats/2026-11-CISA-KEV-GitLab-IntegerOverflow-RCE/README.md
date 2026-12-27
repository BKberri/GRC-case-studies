# 2026-11-CISA-KEV-GitLab-IntegerOverflow-RCE
**Date:** 2026-10-28 | **Source:** CISA KEV | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
CISA added a maximum-severity GitLab Community Edition and Enterprise Edition vulnerability (CVE-2026-97229, CVSS 10.0) to its Known Exploited Vulnerabilities catalog on 2026-10-28, alongside a companion Cisco Secure Firewall ASA/FTD denial-of-service flaw (CVE-2026-76418, CVSS 8.6, tracked separately as RR-128). CVE-2026-97229 is an integer overflow in GitLab's CI/CD regular-expression validation that lets an unauthenticated attacker execute arbitrary code on a GitLab server via a specially crafted regular expression in a CI/CD configuration. Alpine Linux's own infrastructure team reported an unsuccessful exploitation attempt against it on 2026-10-20 and 2026-10-21, before the flaw was publicly disclosed, confirming real-world targeting. **Program gap note:** both CVE-2026-97229 and CVE-2026-76418 were added to the CISA KEV catalog on 2026-10-28, inside the prior run's (v18, 2026-10-26 to 2026-11-02) report window, but neither was captured at the time. They are logged this run dated to their actual KEV addition date, consistent with this program's no-silent-drop precedent (cf. the TeamCity, Storm-3168, and NIST/NSA/CISA agentic-AI guidance gaps logged in prior runs).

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
- **CVE/Advisory ID:** CVE-2026-97229
- **CVSS Score:** 10.0 (Critical)
- **Affected Technology:** GitLab Community Edition (CE) and Enterprise Edition (EE) 19.2 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2
- **Frameworks Applied:** NIST CSF 2.0, NIST SP 800-53 Rev 5, ISO/IEC 27001:2022, CIS Controls v8
- **Exploitation Status:** Confirmed attempted exploitation (Alpine Linux infrastructure, 2026-10-20/21, unsuccessful); CISA KEV-listed as actively exploited
- **CISA Remediation Due Date:** 2026-11-01 (per CISA alert; this bundle built retroactively as a program-gap catch-up)

## Related Cases
Logged alongside RR-128 (Cisco Secure Firewall ASA/FTD denial-of-service, CVE-2026-76418), added to CISA KEV the same day via the same alert. See Risk Register Version Log v19 for the full program-gap note on how both entries were missed in the prior run's sweep window.
