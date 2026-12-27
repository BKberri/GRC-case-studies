# 2026-12-CISA-Advisory-AgenticOffensiveFrameworks
**Date:** 2026-11-30 (CISA alert; disseminated 2026-12-01) | **Source:** CISA/FBI Joint Advisory, with Canadian Centre for Cyber Security contribution | **Category:** AI-Governance / IT-OT-Threats (dual-category) | **Risk Rating:** Critical

## Summary
CISA and the FBI, with the Canadian Centre for Cyber Security, issued "Defending Against Malicious Use of Agentic Offensive Frameworks" (AOFs) on 2026-11-30, confirming that threat actors are now using LLM-driven offensive tooling — named in the advisory as ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI — to automate stages of intrusion activity and operate at a speed and scale no manual, human-paced campaign can match. As of November 2026, CISA states it has observed and responded to numerous AOF-enabled incidents across Federal Civilian Executive Branch (FCEB) agencies, state/local/tribal/territorial (SLTT) governments, and critical infrastructure organizations. This program logs the advisory as its first-ever dedicated AOF/agentic-offensive-tooling finding, distinct from — but directly reinforcing — prior individual incidents already on this register (Storm-3168/JADEPUFFER, RR-### cf. 2026-10 bundle) that this program previously flagged as early, isolated signals of the same trend. The advisory confirms the trend is now a recognized, cross-government threat category, not an isolated incident.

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
- **Advisory:** CISA/FBI joint cybersecurity advisory, contributed to by the Canadian Centre for Cyber Security; cross-referenced against a UK NCSC-UK alert, a Google Cloud Threat Intelligence blog, and a Microsoft Security blog in the same reporting cycle
- **Date Published:** 2026-11-30 (alert); bulletin disseminated 2026-12-01
- **Affected Technology:** Not product-specific — AOFs (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI) are LLM-driven frameworks that use autonomous "super intelligence (SI)" agents to automate existing offensive TTPs against any internet-facing or identity-exposed target
- **Frameworks Applied:** NIST CSF 2.0, NIST SP 800-53 Rev 5, ISO/IEC 27001:2022, NIST AI RMF, MITRE ATLAS, MITRE ATT&CK
- **Exploitation Status:** Confirmed active use; CISA reports "numerous" incidents as of November 2026 across FCEB, SLTT, and critical infrastructure targets
- **Corroborating incident:** Microsoft separately reported (2026-12-02) an AI-assisted actor using Cyber Strike AI to place web shells on three ISP servers in approximately 13 minutes, the same week this advisory was issued — direct, independently verified evidence of the advisory's central claim

## Related Cases
This is this program's first advisory-level (non-CVE) AOF finding, but it formally confirms and generalizes the pattern this program first logged as an isolated incident with Storm-3168/JADEPUFFER (`AI-Governance/2026-10-MSRC-Storm3168-AgenticAzureAttack`, dual-filed with Cloud-Security) — an AI-orchestrated attack that destroyed Azure cloud infrastructure, including backups, in approximately seven minutes. Read together, the two cases show the same capability class moving from a single documented incident to a recognized, named threat-actor-tooling category within about ten weeks.

**Note:** This bundle is duplicated in full under both `Case-studies/AI-Governance/` and `Case-studies/IT-OT-Threats/` per this program's multi-category case convention, since the advisory is simultaneously an AI-governance/emerging-risk finding and a live threat to federal and critical-infrastructure IT/OT environments.
