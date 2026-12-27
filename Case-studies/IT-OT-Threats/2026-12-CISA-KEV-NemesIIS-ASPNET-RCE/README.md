# 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE
**Date:** 2026-12-09 | **Source:** Searchlight Cyber (discovery); Microsoft MSRC; CISA KEV (added 2026-12-10) | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
A critical, unauthenticated remote code execution vulnerability nicknamed "NemesIIS" (CVE-2026-142748, CVSS 9.8) affects Microsoft IIS running on ASP.NET/.NET Framework, spanning Windows Server 2012 through Windows Server 2025. Specially crafted characters in an HTTP request path can inject attacker-controlled code into source ASP.NET generates during dynamic compilation — no authentication or user interaction required. Mass internet-wide exploitation attempts began within 24 hours of disclosure; Shadowserver reported large-scale exploitation attempts with payloads dropped, and VulnCheck's scanning identified at least two million internet-facing hosts running some version of IIS. CISA added the CVE to its KEV catalog on 2026-12-10 with a remediation due date of 2026-12-12 — already passed as of this report. Notably, the flaw was discovered using an AI model (OpenAI's Daybreak), making this program's first logged case of an AI-assisted vulnerability-discovery pipeline finding a critical, widely-exploited real-world flaw.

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
- **CVE/Advisory ID:** CVE-2026-142748 "NemesIIS" (CISA KEV, added 2026-12-10)
- **CVSS Score:** 9.8 — Critical
- **Affected Technology:** Microsoft IIS on ASP.NET/.NET Framework, Windows Server 2012–2025; unauthenticated, low-complexity exploitation
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited within 24 hours of disclosure; large-scale internet-wide exploitation attempts observed (Shadowserver, VulnCheck, GreyNoise)
- **CISA Remediation Due Date:** 2026-12-12 (FCEB agencies) — **already passed as of this report**
- **Patch Status:** Fixed in the December 2026 Patch Tuesday release (2026-12-08); interim mitigations (disabling legacy .NET path handling; Azure WAF custom rule) available for systems not yet patched

## Related Cases
Discovered via an AI research-assistance pipeline (OpenAI's Daybreak model), this case is directly relevant to the AI-capability-compression theme this program has tracked since RR-177 (CISA/FBI/CCCS Agentic Offensive Frameworks advisory) and RR-182 (UK AISI GPT-6.2 Astra benchmark) — here the AI assistance aided defensive disclosure rather than offensive exploitation, but the same underlying capability trend applies to vulnerability discovery broadly, cutting both ways. Scale of exposure (2M+ internet-facing IIS hosts) makes this one of the highest-exposure IT-OT findings this program has logged.
