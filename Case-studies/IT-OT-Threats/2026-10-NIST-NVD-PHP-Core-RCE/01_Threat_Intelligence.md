# Threat Intelligence Report, CVE-2026-109618 & CVE-2026-109619
## PHP Core Unauthenticated Remote Code Execution Flaws ("PHP2Shell")

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE
**Date Identified:** 2026-10-21
**Classification:** Critical, Confirmed Active Exploitation Attempts, Not Yet KEV-Listed as of This Report

---

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| CVE IDs | CVE-2026-109618 (memory corruption via out-of-memory cleanup logic); CVE-2026-109619 (stale worker-process state reuse) |
| Vendor / Product | PHP Group, PHP core (affects any application built on PHP, including WordPress and other PHP-based platforms) |
| Affected Versions | PHP 8.5 before 8.5.12; 8.4 before 8.4.27; 8.3 before 8.3.36; 8.2 before 8.2.35. Broader industry reporting (Rapid7 / dev.to roundup) cites an affected range extending back to PHP 7.3.0; PHP 7.3 and earlier (end-of-life branches) have no official fix from the PHP project, though unofficial backports exist for 8.1/8.0/7.4 from some Linux distributions and vendors |
| CVSS Score | 9.2 (CVSS v4.0, both CVEs, per the PHP security team / Wiz Research) |
| CWE | Memory corruption and use of uninitialized/stale memory, leading to unauthenticated remote code execution |
| CISA KEV Status | Not listed as of 2026-10-23, despite CISA, FBI, NSA, and the UK's NCSC urging immediate patching given the severity and scale of exposure |
| Exploitation Status | Amazon telemetry reports broad exploitation attempts in the wild, with first attempts observed 2026-10-17, four days before the patch shipped; public PoC code has circulated, but PHP stated none of the publicly circulated PoCs it reviewed were functional; CISA stated on 2026-10-21 that it had not independently observed exploitation at that point |
| Patch Availability | PHP 8.5.12, 8.4.27, 8.3.36, and 8.2.35 released 2026-10-21 at 14:00 UTC |

## 2. Technical Description

**CVE-2026-109618** arises when a PHP worker process runs out of memory in the middle of handling a request. The cleanup/teardown logic that executes during that out-of-memory condition can read uninitialized or stale memory left over from the in-flight request. An attacker who can trigger this out-of-memory condition in a controlled way can leverage the resulting uninitialized-memory read to achieve remote code execution without authentication.

**CVE-2026-109619** arises because PHP worker processes are commonly reused across multiple requests for performance in standard deployment models. This flaw occurs when internal state from a prior request is not fully cleared before a worker is reused; a subsequent, unrelated request handled by that same worker process can cause PHP to act on that stale internal state, again resulting in remote code execution. Neither flaw requires authentication, user interaction, or an unusual configuration; both are reachable by any attacker able to submit requests to a PHP-based web application.

Both vulnerabilities were discovered by Wiz Research, which has stated that frontier AI models were used both to find the underlying bugs and to chain them into working, weaponizable exploits. This is notable beyond the technical severity: it is one of the first widely reported instances of AI being used as an offensive vulnerability-discovery tool at internet scale, identifying a decade-plus-latent, maximum-severity defect across effectively every actively used PHP branch, rather than in AI's more commonly discussed defensive/triage role. Wiz estimates the resulting exposed population at roughly 70% of the internet, reflecting PHP's overall footprint across the web, including WordPress and other PHP-based platforms; this is a scale estimate of exposure, not a confirmed-compromise count.

## 3. Exploitation Timeline

- **2026-10-17**, Amazon telemetry records the first observed exploitation attempts against the then-undisclosed flaws, four days ahead of the public patch.
- **2026-10-20**, Details of the vulnerabilities leak publicly, ahead of the coordinated disclosure that had been planned for 2026-10-22.
- **2026-10-21, 14:00 UTC**, PHP ships emergency fixed releases (8.5.12, 8.4.27, 8.3.36, 8.2.35), accelerating the original disclosure timeline by one day in response to the leak. CISA issues a statement the same day noting it had not independently observed exploitation at that point, even as Amazon's broader telemetry continued to report exploitation attempts.
- **2026-10-21 onward**, Public proof-of-concept code circulates; PHP states that none of the publicly circulated PoCs it reviewed were functional.
- **2026-10-23**, As of this report, CVE-2026-109618 and CVE-2026-109619 remain absent from the CISA KEV catalog, despite CISA, FBI, NSA, and the UK's NCSC urging immediate patching given the severity and scale of exposure.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.PS-02 (Software Maintained/Replaced/Patched), DE.CM-01 (Network Monitoring), ID.RA-01 (Vulnerabilities in Assets are Identified and Documented, re: end-of-life PHP branch exposure)
- **NIST SP 800-53 Rev 5:** SI-2 (Flaw Remediation), SI-16 (Memory Protection, re: the uninitialized/stale-memory root cause), CM-8 (System Component Inventory, re: tracking PHP versions in use)
- **ISO/IEC 27001:2022:** A.8.8 (Management of Technical Vulnerabilities), A.8.9 (Configuration Management, re: PHP runtime version inventory), A.5.7 (Threat Intelligence)
- **CIS Controls v8:** Control 7 (Continuous Vulnerability Management), Control 2 (Inventory and Control of Software Assets), Control 4 (Secure Configuration of Enterprise Assets and Software)
- **NIST AI RMF (AI 100-1):** MAP function, characterizing AI's demonstrated role in the offensive vulnerability-discovery lifecycle for this case; MANAGE function, treating AI-accelerated vulnerability discovery as a dual-use risk category to be actively monitored and responded to within AI governance programs
- **ISO/IEC 42001:2023:** Relevant as a governance lens on dual-use AI capability, prompting organizations that operate or oversee AI systems capable of security research to evaluate controls around responsible use and disclosure norms as such capability becomes more widely available

## 5. Recommended Immediate Action

Upgrade all PHP installations to 8.5.12, 8.4.27, 8.3.36, or 8.2.35 immediately. For installations still running PHP 7.3.0 or earlier end-of-life branches, apply an available unofficial distro/vendor backport as an interim measure and prioritize migration to a supported version, since the PHP project has issued no official fix for those branches. Review logs on internet-facing PHP hosts for activity consistent with exploitation-attempt patterns covering the period from 2026-10-17 forward, and treat this as Critical regardless of its current absence from the CISA KEV catalog, given the confirmed active-exploitation-attempt telemetry, the unauthenticated/no-prerequisite nature of both flaws, and the scale of exposure.

**Risk Rating: Critical**

---
*Sources: Wiz Research, "PHP2Shell" disclosure (php2shell.com; Wiz blog/X post); SOCRadar, "PHP2Shell (CVE-2026-109618 & CVE-2026-109619): Critical PHP RCE Flaws"; Rapid7, "CVE-2026-109618 and CVE-2026-109619: Critical Unauthenticated Remote Code Execution in PHP"; Tenable, "php2shell FAQ"; CISA public statement (2026-10-21) on exploitation status; Amazon telemetry reporting on broad exploitation (as cited in the above secondary sources).*
