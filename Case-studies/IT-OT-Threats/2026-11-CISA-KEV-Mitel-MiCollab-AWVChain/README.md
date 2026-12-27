# Case Study: Mitel MiCollab AWV Component — Five-CVE Chainable Exploit Cluster

**Bundle Date:** 2026-11-30
**Category:** IT/OT Threats
**Source:** CISA Known Exploited Vulnerabilities (KEV) Catalog + Mitel Product Security Advisory MISA-2026-0012
**Risk Register ID:** RR-165
**Risk Rating:** Critical (25)
**Exploitation Status:** Actively exploited — all five CVEs added to the CISA KEV catalog on 2026-11-25; three of the five carry a CISA BOD 26-04 forensic-triage requirement with a 2026-11-28 remediation due date, and the remaining two a 2026-12-09 due date.

## Summary

Mitel disclosed five vulnerabilities in the Audio, Web and Video Conferencing (AWV) component of its MiCollab unified-communications platform on 2026-11-16, revised 2026-11-24 to update CVE assignments. CISA added all five to the KEV catalog on 2026-11-25. Mitel's own advisory states plainly that "exploiting these vulnerabilities together can significantly amplify their impact" — the chain runs from unauthenticated arbitrary file upload (CVE-2026-133275) through XML injection (CVE-2026-133303, CVSS 9.0) and weak/bypassable authentication on the AWV component (CVE-2026-133311, CVE-2026-133324) to blind OS command injection (CVE-2026-133323, CVSS 10.0) — collectively enabling an unauthenticated attacker to achieve arbitrary command execution on affected MiCollab systems with no user interaction and no credentials.

MiCollab functions as a unified-communications hub (voice, video, messaging, presence) and is frequently internet-facing to support remote and mobile workers, placing it in a similar exposure category to the edge VPN and secure-access appliances that have dominated 2026's KEV additions. Mitel's UC platforms have a recent history of KEV-listed exploitation (CVE-2024-41713 and CVE-2024-55550 were both added to KEV in January 2025), making this vendor a repeat target for threat actors scanning for unpatched collaboration infrastructure.

## Affected Technology

- **Product:** Mitel MiCollab, Audio, Web and Video Conferencing (AWV) component
- **Affected Versions:** 10.3 (10.3.0.18) and earlier
- **Fix:** Mitel-provided patch for release 10.3 (10.3.0.18); see Mitel Knowledge Base article KB000129195. Later MiCollab releases include the fix natively.
- **Mitigation (interim):** Restrict external/internet access to the AWV component where patching cannot be completed immediately.

## CVE Chain

| CVE | CVSS 3.1 | Severity | Weakness | KEV Forensic Triage (BOD 26-04) |
|---|---|---|---|---|
| CVE-2026-133275 | 5.3 | Medium | CWE-434 Unrestricted File Upload | No |
| CVE-2026-133303 | 9.0 | Critical | CWE-91 XML Injection | Yes |
| CVE-2026-133311 | 5.9 | Medium | CWE-1390 Weak Authentication | No |
| CVE-2026-133323 | 10.0 | Critical | CWE-78 OS Command Injection | Yes |
| CVE-2026-133324 | 5.3 | Medium | CWE-636 Not Failing Securely | No |

## Program Notes

This is the fourth full case-study bundle produced in this reporting period (2026-11-23 through 2026-11-30), alongside the GT13/Check Point SmartConsole exploitation update, the federal-agency breach-cluster case, and the Optimizely OPTIMJACK register-to-bundle upgrade. Unlike the OPTIMJACK case, this is a newly logged chain — no prior register entry existed for these CVEs before this run.

## Related Cases

- [Check Point SmartConsole — GT13 Campaign](../2026-07-CISA-KEV-CheckPoint-SmartConsole/README.md) — another UC/infrastructure-management KEV cluster exploited at scale by an AI-driven campaign this same week.

## Artifacts in This Bundle

1. `01_Threat_Intelligence.md`
2. `02_Risk_Assessment.md`
3. `03_BIA.md`
4. `04_Control_Mapping.md`
5. `05_Executive_Summary.md`
6. `06_POAM_Remediation.md`
7. `README.md` (this file)
