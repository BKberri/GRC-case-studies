# Threat Intelligence Report
## WordPress Core Race Condition — Remote Code Execution

**Case ID:** 2026-11-CISA-KEV-WordPress-Core-RaceCondition-RCE
**Date Identified:** 2026-11-04 (CISA KEV addition date)
**Classification:** Critical, CISA KEV-Listed, High-Volume Mass Scanning

---

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| CISA KEV Addition | 2026-11-04 |
| Vendor / Product | WordPress Core |
| Vulnerability Type | Race condition in file-handling logic, exploitable under specific site-configuration conditions |
| Exploitation Status | CISA KEV-listed as actively exploited; very high-volume automated internet-wide scanning observed |
| Exploitability Scope | Configuration-conditional (not every WordPress installation is affected), but WordPress's large market share means the absolute number of exploitable sites is still very large |

## 2. Technical Description

The vulnerability is a race-condition weakness in how WordPress Core handles certain file operations, which an attacker can exploit under specific site-configuration conditions to achieve remote code execution on the hosting server. Because WordPress powers a very substantial share of the world's public-facing websites, including a large number of small-business and individually-managed sites that may lag on patch cycles, this finding has produced an unusually high volume of automated scanning and exploitation attempts relative to many other CVEs this program has tracked - a function of target population size rather than exploit sophistication. Sites running affected configurations and reachable from the internet, which is the default deployment posture for virtually all WordPress sites, are directly exposed.

## 3. Attack Chain

1. An attacker runs automated internet-wide scanning to identify WordPress sites running the vulnerable configuration.
2. The attacker triggers the race condition in WordPress Core's file-handling logic through a crafted request sequence, exploiting the timing window to achieve unauthorized file write or code execution.
3. The attacker establishes a web shell or other persistence mechanism on the compromised site, gaining the ability to modify site content, access the underlying hosting environment, or pivot to other sites on shared hosting infrastructure.
4. Given the scanning volume observed, any unpatched, internet-reachable WordPress site running the affected configuration should be considered a likely scanning target even if not yet confirmed compromised.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.PS-02 (software maintained/patched), DE.CM-01 (monitoring for anomalous file-system changes)
- **NIST SP 800-53 Rev 5:** SI-2 (Flaw Remediation), SI-10 (Information Input Validation), AU-6 (Audit Review for anomalous file writes)
- **CIS Controls v8:** Control 7 (Continuous Vulnerability Management), Control 16 (Application Software Security)
- **ISO/IEC 27001:2022:** A.8.8 (Management of Technical Vulnerabilities), A.8.28 (Secure Coding)

## 5. Recommended Immediate Action

Update WordPress Core to the patched version immediately on every managed site, and audit site configuration against the specific conditions that make this race condition exploitable. Given the high scanning volume already observed, review web server and file-integrity logs for unexpected file writes or modifications since disclosure, and treat any unpatched, internet-reachable site as a likely scan target requiring prompt remediation rather than routine patch scheduling.

**Risk Rating: Critical**

---
*Sources: CISA Known Exploited Vulnerabilities catalog addition (2026-11-04); WordPress Core security release notes; independent security research on post-disclosure scanning volume.*
