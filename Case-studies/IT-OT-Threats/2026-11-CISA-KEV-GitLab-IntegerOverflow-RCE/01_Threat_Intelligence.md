# Threat Intelligence Report, CVE-2026-97229
## GitLab CE/EE Integer Overflow — Unauthenticated Remote Code Execution

**Case ID:** 2026-11-CISA-KEV-GitLab-IntegerOverflow-RCE
**Date Identified:** 2026-10-28 (CISA KEV addition date; underlying GitLab advisory published 2026-10-21)
**Classification:** Critical, CISA KEV-Listed, Actively Targeted

---

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| CVE ID | CVE-2026-97229 |
| CISA KEV Addition | 2026-10-28, via CISA alert "CISA Adds Two Known Exploited Vulnerabilities to Catalog" |
| Vendor / Product | GitLab Community Edition (CE) and Enterprise Edition (EE) |
| Affected Versions | 19.2 before 19.2.8; 19.3 before 19.3.5; 19.4 before 19.4.2 |
| CVSS Score | 10.0 (Critical) |
| Vulnerability Type | Integer overflow or wraparound (CWE-190) in regular-expression validation |
| Exploitation Status | CISA KEV-listed as actively exploited; Alpine Linux reported an attempted (unsuccessful) exploitation against its own infrastructure on 2026-10-20 and 2026-10-21 |
| Patch Availability | GitLab 19.2.8, 19.3.5, 19.4.2 |
| Discovered By | Researcher "joaxcar" via GitLab's HackerOne bug bounty program |

## 2. Technical Description

The flaw is an integer overflow caused by weak validation of regular expressions supplied in CI/CD pipeline configuration. Under certain conditions, an unauthenticated user can submit a specially crafted regular expression in a CI/CD configuration that triggers the overflow, allowing arbitrary code execution on the GitLab server itself — not merely within a CI job's sandboxed runner, but on the server hosting the GitLab instance. Because GitLab is frequently exposed to the internet to support external contributors, CI/CD webhooks, and remote developer access, a self-hosted instance with an internet-reachable web interface is directly exposed to this attack without any authentication step.

Alpine Linux's infrastructure team publicly confirmed that an unknown attacker attempted to exploit this exact vulnerability against Alpine's own GitLab-based infrastructure on 2026-10-20 and 2026-10-21 — before GitLab's public disclosure — and that the attempt failed. This is independent, named-victim confirmation of real-world targeting, distinct from and more concrete than a generic "KEV-listed as exploited" designation.

## 3. Attack Chain

1. An unauthenticated attacker identifies an internet-reachable GitLab CE/EE instance running an affected version (19.2 before 19.2.8, 19.3 before 19.3.5, or 19.4 before 19.4.2).
2. The attacker submits a CI/CD configuration (for example, via a public project, merge request, or any path that reaches GitLab's CI/CD configuration parser) containing a specially crafted regular expression designed to trigger the integer overflow.
3. The overflow corrupts internal state during regular-expression validation, and GitLab executes attacker-controlled code with the privileges of the GitLab server process.
4. The attacker now has code execution on the GitLab host itself, with access to source code, CI/CD secrets, deployment credentials, and any downstream systems GitLab is configured to reach.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.PS-02 (software maintained/patched), DE.CM-01 (network/host monitoring), PR.AA-01 (identity/credential management, re: the server's own privileged access to CI/CD secrets)
- **NIST SP 800-53 Rev 5:** SI-2 (Flaw Remediation), SI-10 (Information Input Validation — direct root cause), RA-5 (Vulnerability Monitoring and Scanning)
- **ISO/IEC 27001:2022:** A.8.28 (Secure Coding), A.8.8 (Management of Technical Vulnerabilities), A.5.23 (Information Security for Use of Cloud Services, re: self-hosted exposure)
- **CIS Controls v8:** Control 7 (Continuous Vulnerability Management), Control 16 (Application Software Security)

## 5. Recommended Immediate Action

Upgrade every self-hosted GitLab CE/EE instance to 19.2.8, 19.3.5, or 19.4.2 immediately. Until upgraded, restrict GitLab web and API access to a trusted network or VPN where the organization's workflow allows it, since the flaw requires no authentication. Audit CI/CD pipeline configuration history and GitLab server logs for anomalous regular-expression payloads or unexpected process activity around the 2026-10-20 to 2026-10-28 window, and rotate any CI/CD secrets, deployment tokens, or source-control credentials the GitLab instance held if compromise cannot be ruled out.

**Risk Rating: Critical**

---
*Sources: Security Affairs, "U.S. CISA adds GitLab and Cisco flaws to its Known Exploited Vulnerabilities catalog" (2026-10-30); CISA alert, "CISA Adds Two Known Exploited Vulnerabilities to Catalog" (2026-10-28); GitLab patch release notes, "GitLab 19.4.2 released"; Alpine Linux, "GitLab security incident: CVE-2026-97229" (2026-10-2x); SecurityWeek, "Max-Severity GitLab Vulnerability Exploited Against Alpine Linux."*
