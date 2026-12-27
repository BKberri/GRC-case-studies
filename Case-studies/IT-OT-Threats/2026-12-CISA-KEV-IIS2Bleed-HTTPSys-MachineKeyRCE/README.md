# 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE
**Date:** 2026-12-16 | **Source:** Microsoft MSRC; Offensive Security; CISA KEV (added 2026-12-16) | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
CVE-2026-145705 ("IIS2Bleed") is an out-of-bounds read in the Windows HTTP.sys driver's HTTP/2 and HTTP/3 multipart range-response handling, disclosing adjacent server memory — including IIS web.config contents and ASP.NET machine keys — to an unauthenticated attacker. Microsoft rated the CVE-level flaw 7.5/"Exploitation Less Likely," but independent researchers demonstrated within days of the 2026-12-08 patch that the leaked machine keys enable forged ASP.NET ViewState payloads, chaining into a claimed full remote code execution path scored 9.8. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-12-16 as part of a 22-CVE batch, confirming active exploitation, with a federal remediation deadline of 2026-12-19. Patching alone does not remediate prior exposure: machine keys stolen before patch deployment remain valid and usable, making key rotation a mandatory parallel remediation step.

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
- **CVE/Advisory ID:** CVE-2026-145705 "IIS2Bleed" (CISA KEV, added 2026-12-16)
- **CVSS Score:** 7.5 (Microsoft, CVE-level) / 9.8 (independent researcher, full chain) — Critical by chained impact
- **Affected Technology:** Windows Server 2019/2022/2025, Windows 10/11 (multiple builds) running IIS with HTTP/2 or HTTP/3 enabled; Siemens SSA-774070 confirms affected Siemens industrial products on the same Windows/IIS stack
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited; CISA KEV-listed 2026-12-16 (patch released 2026-12-08, public PoC for disclosure stage by 2026-12-10, claimed full RCE chain published by 2026-12-11)
- **CISA Remediation Due Date:** 2026-12-19 (FCEB agencies)
- **Patch Status:** Fixed 2026-12-08; key rotation required separately regardless of patch status

## Related Cases
This program's second named "Bleed"-pattern memory-disclosure finding of 2026 and its third Microsoft/IIS-adjacent critical finding this program has logged this quarter (cf. 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE, RR-186, logged the prior week against the same ASP.NET/IIS stack). The vendor-score-vs-chain-impact gap documented here (7.5 CVE-level vs. 9.8 chained) is a methodology point worth carrying into future information-disclosure findings adjacent to cryptographic key material, where component-level CVSS can materially understate real-world risk.
