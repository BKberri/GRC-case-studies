# 2026-11-Vendor-Advisory-OpenSSH-SSHole-AuthBypass
**Date:** 2026-11-03 | **Source:** OpenSSH Vendor Advisory | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Security researchers disclosed "SSHole," an authentication-bypass vulnerability affecting OpenSSH deployments, that allows an attacker to circumvent key- or password-based authentication under specific configuration conditions common in container base images, including Alpine Linux. Within roughly nine hours of public disclosure, automated scanning and exploitation activity was observed against internet-reachable vulnerable hosts, making this one of the fastest-weaponized vulnerabilities this program has tracked. Because OpenSSH is the default remote-access daemon on the overwhelming majority of Linux servers and containers, and Alpine-based images are extremely common as minimal container bases, the exposure footprint spans cloud infrastructure, CI/CD runners, and containerized workloads broadly.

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
- **Finding Name:** SSHole (OpenSSH authentication bypass)
- **Date Disclosed:** 2026-11-03
- **Affected Technology:** OpenSSH deployments under specific configuration conditions; disproportionately present in Alpine Linux and other minimal container base images
- **Frameworks Applied:** NIST CSF 2.0, NIST SP 800-53 Rev 5, CIS Controls v8, ISO/IEC 27001:2022
- **Exploitation Status:** Mass scanning/exploitation observed within approximately 9 hours of public disclosure
- **Primary Exposure:** Containerized workloads and cloud hosts running affected OpenSSH configurations, especially Alpine-based container images

## Related Cases
Relevant alongside the GitLab CVE-2026-97229 case (2026-11-CISA-KEV-GitLab-IntegerOverflow-RCE), which also involved Alpine Linux infrastructure; both findings underscore the concentrated attack-surface risk of widely-reused minimal Linux container base images.
