# 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain
**Date:** 2026-12-16 (KEV listing) / originally logged 2026-12-07 as RR-180 | **Source:** Veeam Security Advisory (KB4893); CCCS; CISA KEV | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Veeam Service Provider Console (VSPC) contains a chainable pair of flaws — CVE-2026-58072 (path traversal / arbitrary file write, CVSS 9.0) and CVE-2026-58073 (authentication bypass via agent impersonation, CVSS 9.5) — patched by Veeam in August 2026 (KB4893) but confirmed under active ransomware-actor exploitation by the Canadian Centre for Cyber Security. This program first logged the pair as register-only risk RR-180 on 2026-12-07, ahead of any CISA KEV listing, based on that independent confirmation. CISA formally added both CVEs to its Known Exploited Vulnerabilities catalog on 2026-12-16 as part of a 22-CVE batch, confirming the exploitation this program had already flagged and setting a federal remediation deadline of 2026-12-19. Because VSPC centrally manages backup agents across every tenant it serves, a management-plane compromise carries multi-tenant blast radius and fits the well-established pattern of ransomware actors targeting backup infrastructure specifically to eliminate victims' recovery options.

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
- **CVE/Advisory ID:** CVE-2026-58072 (CVSS 9.0) and CVE-2026-58073 (CVSS 9.5) — CISA KEV, added 2026-12-16
- **Risk Register ID:** RR-180 (register-only, logged 2026-12-07; upgraded to this full bundle 2026-12-16 upon KEV confirmation — no new Risk ID created, per this program's duplicate-row-check and register-to-bundle-upgrade conventions)
- **Affected Technology:** Veeam Service Provider Console (instances not updated to KB4893, August 2026, or later)
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Independently confirmed by CCCS prior to KEV listing; CISA KEV-confirmed 2026-12-16
- **CISA Remediation Due Date:** 2026-12-19 (FCEB agencies)
- **Patch Status:** Fixed August 2026 (KB4893); VSPC 9.4 reportedly GA 2026-12-15, exact fix-build mapping not independently confirmed in available secondary reporting

## Related Cases
This is this program's register-to-bundle upgrade of RR-180, following the same pattern as the November 2026 Optimizely OPTIMJACK upgrade (2026-11-CISA-KEV-Optimizely-OPTIMJACK). It continues this program's standing backup/MSP-platform-as-ransomware-target watch category (cf. 2026-11-CISA-KEV-Mitel-MiCollab-AWVChain) and is logged the same week as three other findings from the same 2026-12-16 22-CVE KEV mega-batch (Cisco ASA/FTD, IIS2Bleed, and the combined legacy-CVE batch register entry).
