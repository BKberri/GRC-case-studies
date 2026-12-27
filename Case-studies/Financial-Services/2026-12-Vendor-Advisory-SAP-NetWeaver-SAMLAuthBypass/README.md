# 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass
**Date:** 2026-12-16 | **Source:** Onapsis; SAP Security Patch Day (Note #3849308); BleepingComputer; SecurityWeek | **Category:** Financial-Services | **Risk Rating:** Critical

## Summary
SAP NetWeaver Application Server ABAP and the ABAP Platform contain a maximum-severity (CVSS 10.0) SAML 2.0 authentication-bypass vulnerability (CVE-2026-120017): any deployment with SAML SSO enabled accepts a forged assertion without verifying it against the identity provider, letting an attacker who knows an existing username — including SAP's universal SAP* or DDIC privileged accounts, which require no guessing — log in with zero credentials. SAP patched the flaw on 2026-11-10 (Security Note #3849308); Onapsis confirmed active exploitation beginning the second week of December 2026, roughly a month later, consistent with attackers reverse-engineering the fix faster than the SAP customer base applied it. Because NetWeaver AS ABAP underpins SAP's ERP and finance product lines, this finding carries direct SOX Section 404 internal-controls-over-financial-reporting implications in addition to standard IT security risk.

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
- **CVE/Advisory ID:** CVE-2026-120017 (SAP Security Note #3849308)
- **CVSS Score:** 10.0 — Critical (maximum possible score)
- **Affected Technology:** SAP NetWeaver Application Server ABAP / ABAP Platform (ECC, S/4HANA, and other ABAP-based SAP products) with SAML 2.0 SSO enabled
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8, SOX Section 404
- **Exploitation Status:** Actively exploited since the second week of December 2026 per Onapsis telemetry — roughly one month after the patch shipped
- **Patch Status:** Fixed 2026-11-10 (SAP Security Note #3849308)

## Related Cases
This is this program's second SAP-platform finding of 2026 (cf. RR-012 SAP, if applicable) and its first SAML-specific authentication-bypass finding against core ERP/finance infrastructure. The month-long patch-gap-to-exploitation window reinforces a pattern this program has now observed across several vendor ecosystems (cf. Atlassian Data Center CVE-2026-21589, exploited within hours of PoC release; PHP2Shell, exploited within days) that attacker reverse-engineering speed increasingly outpaces standard enterprise patch-testing cadence for high-severity authentication flaws — a standing argument for emergency fast-track patch processes specifically for CVSS 9.5+ authentication-bypass findings, independent of platform.
