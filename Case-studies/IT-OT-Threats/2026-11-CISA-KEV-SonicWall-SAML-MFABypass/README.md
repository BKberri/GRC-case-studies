# 2026-11-CISA-KEV-SonicWall-SAML-MFABypass
**Date:** 2026-11-16 | **Source:** CISA KEV / SonicWall PSIRT | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
SonicWall SonicOS is the operating system running on SonicWall's SSL-VPN and firewall appliances, widely deployed as the remote-access gateway for small and mid-sized enterprise networks. CVE-2026-19868 is an authentication-logic flaw that allows an attacker to bypass SAML-enforced multi-factor authentication (MFA) on SonicWall SSL-VPN, defeating the one control most organizations rely on to prevent credential-stuffing or password-reuse attacks from turning into a full remote-access compromise. SonicWall confirmed active exploitation and patched the flaw; CISA added it to the Known Exploited Vulnerabilities catalog on 2026-11-06. **Program gap note:** 2026-11-06 falls inside the prior run's report window (2026-11-02 through 2026-11-09, closed out as Version v19), but this finding was not captured at the time. It is logged this run dated to its actual KEV-addition date, consistent with this program's standing no-silent-drop practice (the same pattern previously applied to the TeamCity, Storm-3168, and NIST/NSA/CISA agentic-AI-guidance gaps).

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
- **CVE/Advisory ID:** CVE-2026-19868 (CISA KEV)
- **CVSS Score:** Not confirmed to a specific numeric value in reporting reviewed as of this report; treat as Critical given confirmed MFA-bypass-to-remote-access impact and KEV listing.
- **Affected Technology:** SonicWall SonicOS — SSL-VPN component, specifically the SAML-based MFA enforcement path.
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001:2022, CIS Controls v8
- **Exploitation Status:** Actively exploited in the wild; SonicWall's own advisory and CISA's KEV listing both confirm.
- **CISA Remediation Due Date:** Per standard KEV cadence for actively exploited remote-access flaws; confirm exact date against the live CISA KEV catalog entry at remediation time, since the precise due date was not confirmed in secondary reporting reviewed for this report.
- **Ransomware campaign use:** Not confirmed either way in reporting reviewed.
- **Program Gap:** KEV addition (2026-11-06) fell inside the prior run's window and was missed at the time; logged this run per no-silent-drop practice.

## Related Cases
SSL-VPN/remote-access gateway authentication-bypass findings are a recurring high-priority category for this program (see `2026-05-RR-001-Ivanti-ConnectSecure`, `2026-09-CISA-KEV-CheckPoint-QuantumGateway-VPNChain`, `2026-09-CISA-KEV-Citrix-NetScaler-ZeroDayRCE`). An MFA-bypass specifically (rather than a generic auth bypass) is a distinct and higher-priority sub-pattern because it defeats the compensating control most organizations deploy specifically to offset credential-theft risk — this finding should be read alongside this program's standing guidance that VPN/remote-access MFA enforcement cannot be assumed resilient against vendor-specific implementation flaws.
