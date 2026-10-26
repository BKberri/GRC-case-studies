# Case Study: PHP Core Unauthenticated Remote Code Execution Flaws Discovered via AI-Assisted Vulnerability Research ("PHP2Shell", CVE-2026-109618 & CVE-2026-109619)

**Category:** IT-OT-Threats | **Date Identified:** 2026-10-21 | **Risk Rating:** Critical

## Overview

This case study documents "PHP2Shell", CVE-2026-109618 and CVE-2026-109619, two CVSS 9.2 (v4.0) unauthenticated remote-code-execution flaws in PHP core discovered by Wiz Research with the assistance of frontier AI models used to find the underlying bugs and chain them into working exploits. The flaws affect PHP 8.5 before 8.5.12, 8.4 before 8.4.27, 8.3 before 8.3.36, and 8.2 before 8.2.35, with broader industry reporting citing an affected range extending back to PHP 7.3.0; Wiz estimates the exposed population at roughly 70% of the internet given PHP's overall footprint across the web, including WordPress and other PHP-based platforms. Details leaked publicly on 2026-10-20 ahead of a planned 2026-10-22 coordinated disclosure, and PHP shipped emergency fixed releases on 2026-10-21; Amazon telemetry reports exploitation attempts beginning 2026-10-17, four days before a patch existed. As of this report, the CVEs are not listed on the CISA Known Exploited Vulnerabilities catalog, despite CISA, FBI, NSA, and the UK's NCSC urging immediate patching given the severity and scale.

## Why This Case Was Selected

This case is a useful teaching example on two independent axes. First, it is a critical, unauthenticated, confirmed-active-exploitation-attempt vulnerability affecting a very large share of internet-facing infrastructure that has not yet received formal CISA KEV listing, consistent with this program's past practice of building full bundles for confirmed-active, high-impact findings ahead of KEV listing (see this program's prior Atlassian CVE-2026-21589 case). Second, and more unusually, it is one of the first widely reported instances of frontier AI models being used to discover and chain a decade-plus-latent, maximum-severity vulnerability at internet scale, rather than in AI's more commonly discussed defensive-triage role. That second point is directly relevant to AI governance programs evaluating dual-use AI capability, responsible-disclosure norms, and the prospect that threat actors could apply similar AI-assisted discovery techniques themselves.

## Artifacts in This Bundle

1. [01_Threat_Intelligence.md](01_Threat_Intelligence.md), Vulnerability technical details, exploitation timeline, framework mapping
2. [02_Risk_Assessment.md](02_Risk_Assessment.md), Likelihood/impact scoring and residual risk analysis
3. [03_BIA.md](03_BIA.md), Business impact analysis across confidentiality/integrity/availability/regulatory/reputational dimensions
4. [04_Control_Mapping.md](04_Control_Mapping.md), NIST CSF 2.0, NIST 800-53, ISO 27001, CIS Controls v8 mapping
5. [05_Executive_Summary.md](05_Executive_Summary.md), Plain-English summary for CISO/board audiences
6. [06_POAM_Remediation.md](06_POAM_Remediation.md), Plan of Action & Milestones with specific remediation steps and owners

## Key Sources

- Wiz Research, "PHP2Shell" disclosure (php2shell.com; Wiz blog/X post)
- SOCRadar, "PHP2Shell (CVE-2026-109618 & CVE-2026-109619): Critical PHP RCE Flaws"
- Rapid7, "CVE-2026-109618 and CVE-2026-109619: Critical Unauthenticated Remote Code Execution in PHP"
- Tenable, "php2shell FAQ"
- CISA public statement (2026-10-21) on exploitation status
- Amazon telemetry reporting on broad exploitation (as cited in the above secondary sources)

---
*Part of the Blaise Kingko GRC Intelligence Program. Updated weekly with current threat intelligence and framework guidance as of the listed date.*
