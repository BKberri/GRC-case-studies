# 2026-11-CISA-KEV-WordPress-Core-RaceCondition-RCE
**Date:** 2026-11-04 | **Source:** CISA KEV | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
CISA added a WordPress Core vulnerability to its Known Exploited Vulnerabilities catalog on 2026-11-04 after confirming active exploitation. The flaw is a race-condition weakness in WordPress Core's file-handling logic that allows an attacker to achieve remote code execution under specific site-configuration conditions. Because WordPress powers a very large share of all public-facing websites, the vulnerability has driven an extremely high volume of automated internet-wide scanning and exploitation attempts since disclosure, making it one of the broadest-exploited-at-scale findings this program has logged, even though the underlying flaw requires specific configuration conditions to be exploitable rather than affecting every WordPress site universally.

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
- **CISA KEV Addition Date:** 2026-11-04
- **Affected Technology:** WordPress Core, under specific site-configuration conditions related to file-handling race conditions
- **Frameworks Applied:** NIST CSF 2.0, NIST SP 800-53 Rev 5, CIS Controls v8, ISO/IEC 27001:2022
- **Exploitation Status:** CISA KEV-listed as actively exploited; very high-volume automated scanning observed internet-wide given WordPress's market share
- **Primary Driver of Severity:** Scale - WordPress's dominant market share of public websites means even a configuration-conditional flaw produces a very large absolute number of exploitable targets

## Related Cases
Logged in the same reporting window as the GitLab CVE-2026-97229 and Cisco ASA/FTD findings; all three reflect a broader theme this cycle of CISA KEV additions targeting widely-deployed, internet-facing platforms (CMS, DevOps, and network-security infrastructure respectively).
