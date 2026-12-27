# Threat Intelligence Report
## 2026-12-CISA-KEV-PingIDM-PrivEsc-Chain
**Date:** 2026-12-04 | **Source:** Ping Identity; CISA KEV | **Severity:** Critical | **Category:** Cloud-Security (IAM)

## Executive Overview
Ping Identity's PingIDM identity-management platform contains two critical, chainable vulnerabilities disclosed in Advisory PingIDM-SECADV202607 and added to CISA's KEV catalog on 2026-12-04. Together, they allow a lower-privileged authenticated user to escalate to arbitrary code execution on the IDM server itself — the platform that governs identity and access decisions across every application PingIDM serves.

## Technical Details

### Finding 1 — CVE-2026-80326 (KEV, actively exploited)
- **CVSS Score:** 8.8 (CVSS 3.1: AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) / 9.3 (CVSS 4.0)
- **CWE:** CWE-281 — Improper Preservation of Permissions
- **Description:** A lower-privileged user can bypass field-level access controls through managed-object copying, allowing them to obtain elevated privileges or gain unauthorized control over the application.
- **Affected Versions:** PingIDM 7.0.0–7.0.4, 7.1.0–7.1.6, 7.2.0–7.2.2, 7.3.0–7.3.3, 7.4.0–7.4.3, 7.5.0–7.5.3, 8.0–8.0.2, 8.1–8.1.1

### Finding 2 — CVE-2026-80325 (KEV, actively exploited)
- **CVSS Score:** 9.9 (CVSS 3.1, Scope Changed: AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) / 9.3 (CVSS 4.0)
- **CWE:** CWE-732 — Incorrect Permission Assignment for Critical Resource
- **Description:** An authenticated user can use policy object validation to execute arbitrary scripts on the IDM server, allowing a user to gain unauthorized control over the application.
- **Affected Versions:** PingIDM 7.3.0–7.3.3, 7.4.0–7.4.3, 7.5.0–7.5.3, 8.0–8.0.2, 8.1–8.1.1
- **New-install note:** New installations of 8.1.2, 8.0.3, and 7.5.4 are unaffected by default, but upgrading an existing deployment to one of these versions requires a configuration update to actually be protected — an upgrade alone does not close the gap without that additional step.

### Chained Attack Path
1. A lower-privileged authenticated user exploits CVE-2026-80326's managed-object-copying flaw to bypass field-level access controls and obtain elevated privileges within PingIDM.
2. Using that elevated access (or, per the vendor's description, independently as any authenticated user), the attacker exploits CVE-2026-80325's policy-object-validation flaw to execute arbitrary scripts on the IDM server.
3. The result is server-level code execution on the identity-management platform itself — a compromise of the system that governs identity and access decisions across every downstream application PingIDM serves.

### Exploitation Status
Both CVEs are confirmed actively exploited per CISA's KEV listing; both carry an FCEB remediation deadline of 2026-12-07.

## Intelligence Source Links
- Ping Identity Security Advisory PingIDM-SECADV202607: https://support.pingidentity.com/s/article/PingIDM-SECADV202607
- CISA KEV Catalog, CVE-2026-80325: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-80325
- CISA KEV Catalog, CVE-2026-80326: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-80326
- NVD, CVE-2026-80325: https://nvd.nist.gov/vuln/detail/CVE-2026-80325
- NVD, CVE-2026-80326: https://nvd.nist.gov/vuln/detail/CVE-2026-80326
- Ping Identity product downloads (PingIDM): https://product-downloads.pingidentity.com/browse/idm/featured
