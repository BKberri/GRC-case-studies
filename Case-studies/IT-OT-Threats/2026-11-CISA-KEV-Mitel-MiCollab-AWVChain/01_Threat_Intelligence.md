# Threat Intelligence: Mitel MiCollab AWV Component — Five-CVE Chain

## Source Documentation

- Mitel Product Security Advisory MISA-2026-0012 (first issued 2026-11-16, revised 2026-11-24 to correct CVE assignments)
- CISA Known Exploited Vulnerabilities Catalog, entries added 2026-11-25 for all five CVEs
- CISA Binding Operational Directive 26-04 (BOD 26-04), forensic triage and remediation-timeline requirements

## Vulnerability Detail

All five vulnerabilities reside in the Audio, Web and Video Conferencing (AWV) component of MiCollab, a feature frequently exposed to the internet to support external conferencing and remote collaboration.

**CVE-2026-133275 (CWE-434, CVSS 5.3, Medium):** Unauthenticated arbitrary file upload due to insufficient file-type validation in the AWV component. Allows an attacker to place arbitrary files on the target system — the foundational step for several chained exploitation paths (e.g., staging a payload for later injection).

**CVE-2026-133303 (CWE-91, CVSS 9.0, Critical):** XML injection vulnerability allowing an unauthenticated attacker to leverage pre-staged malicious content (such as a file placed via CVE-2026-133275) to execute arbitrary commands, with full impact to confidentiality, integrity, and availability (CVSS vector includes Scope:Changed, C:H/I:H/A:H).

**CVE-2026-133311 (CWE-1390, CVSS 5.9, Medium):** Weak/improper authentication allowing an unauthenticated attacker with knowledge of a system-generated random identifier, or pre-staged content, to access sensitive information. Mitel notes this is scoped to the affected AWV functionality and does not grant unrestricted file-system access.

**CVE-2026-133323 (CWE-78, CVSS 10.0, Critical):** Blind OS command injection due to insufficient parameter sanitization. The maximum-severity entry in the chain — unauthenticated, network-exploitable, no privileges or user interaction required, full impact to integrity and availability with a changed scope.

**CVE-2026-133324 (CWE-636, CVSS 5.3, Medium):** Authentication bypass due to improper failure handling in the AWV component, allowing an unauthenticated attacker to perform unauthorized actions within the application context.

Mitel's advisory explicitly warns that these five issues are not independent: "Exploiting these vulnerabilities together can significantly amplify their impact." The practical read is a chain — stage a file (CVE-2026-133275), leverage weak authentication or the fail-open bypass to reach restricted functionality (CVE-2026-133311 / CVE-2026-133324), and trigger injection to command execution (CVE-2026-133303 / CVE-2026-133323) — consistent with how CISA and Mitel have jointly flagged the cluster as a unified exploitation path rather than five unrelated bugs.

## CISA KEV Confirmation

CISA added all five CVEs to the KEV catalog on 2026-11-25. Three of the five (CVE-2026-133275, CVE-2026-133303, CVE-2026-133323) are flagged as requiring forensic triage under BOD 26-04 — note that CISA's forensic-triage flag is not a strict proxy for CVSS severity alone; it also reflects CISA's assessment of exploitation characteristics, and here it is set on both the file-upload entry point and the two injection/command-execution endpoints of the chain, consistent with their role in a working intrusion path. The remediation due date for those three is 2026-11-28 (a 3-day window from KEV addition); CVE-2026-133311 and CVE-2026-133324 carry a 2026-12-09 due date (14 days). No ransomware-campaign usage has been confirmed as of this writing; CISA's "Known To Be Used in Ransomware Campaigns" field is marked "Unknown" for all five.

## Why This Matters Beyond the CVSS Scores

Unified-communications platforms like MiCollab sit at a privileged network position: they typically have authenticated trust relationships with PBX/telephony infrastructure, directory services, and in many deployments, SIP trunking to the PSTN. A successful command-injection foothold on the AWV component is a pivot point into the broader voice/collaboration estate, not an isolated web-app compromise. This is the same threat category that produced two Mitel MiCollab KEV entries in January 2025 (CVE-2024-41713, CVE-2024-55550) — this vendor's AWV and NuPoint components have now been the subject of KEV-confirmed exploitation in consecutive years.

## Sources

- Mitel Product Security Advisory MISA-2026-0012: https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk
- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-133323 (and corresponding NVD pages for the other four CVEs)

## Risk Scoring

| Factor | Rating | Rationale |
|---|---|---|
| Likelihood | 5 | Confirmed actively exploited; KEV-listed with BOD 26-04 forensic-triage requirement on the critical path entries; unauthenticated, network-exploitable, no user interaction |
| Impact | 5 | Chain enables unauthenticated arbitrary command execution (CVSS 10.0) on unified-communications infrastructure with trust relationships into telephony/directory systems |
| **Risk Score** | **25 (Critical)** | Likelihood × Impact |
