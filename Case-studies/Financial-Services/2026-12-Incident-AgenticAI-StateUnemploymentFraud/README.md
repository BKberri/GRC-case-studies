# 2026-12-Incident-AgenticAI-StateUnemploymentFraud
**Date:** 2026-12-04 (attacks began) / 2026-12-10 (AP reporting) | **Source:** Associated Press; Washington Post; U.S. Dept. of Labor Office of Inspector General; Fortune | **Category:** AI-Governance (dual: Financial-Services) | **Risk Rating:** High

## Summary
Beginning on or around 2026-12-04, state unemployment-benefits systems in at least 17 U.S. states experienced a wave of fraudulent-claim activity consistent with AI-agentic attack tooling, including dramatic spikes in new claims and an unusual volume of changes to claimants' email addresses and banking details — the classic precursor pattern for benefits-payment fraud. At least nine states (Kansas, Maryland, Missouri, New Jersey, Pennsylvania, South Carolina, South Dakota, Texas, Wisconsin) took their online portals offline at some point during the incident; the U.S. Department of Labor Office of Inspector General confirmed a criminal investigation is underway. Independent reporting ties the broader trend to repurposed agentic-AI offensive tooling — specifically Artex, a publicly released AI platform originally built for authorized attack simulation and later weaponized, alongside similar tools (HexStrike AI, PentAGI, CyberStrikeAI) — directly substantiating the threat pattern described in the 2026-11-30 joint CISA/FBI/CCCS Agentic Offensive Frameworks advisory this program logged as RR-177. This is the first large-scale, real-world, multi-victim incident this program has logged that directly operationalizes that advisory's warning.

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
- **Advisory/Incident ID:** N/A — multi-state incident; U.S. Dept. of Labor OIG criminal investigation confirmed
- **Scope:** At least 17 U.S. state unemployment-benefits systems affected; at least 9 states took portals offline
- **Tooling Implicated:** Artex (publicly released mid-2026 as an authorized-testing AI agent, later weaponized; removed from GitHub by its developer in October 2026, though copies continued to circulate), alongside comparable tools HexStrike AI, PentAGI, and CyberStrikeAI
- **Attack Pattern:** Large spikes in new unemployment claims combined with an unusual volume of claimant email and banking-detail changes — consistent with automated, agentic exploitation of identity-verification and account-update workflows at machine speed
- **Frameworks Applied:** NIST AI RMF, MITRE ATLAS, NIST CSF 2.0, ISO 42001
- **Direct Precedent in This Register:** RR-177 (2026-11-30 joint CISA/FBI/CCCS Agentic Offensive Frameworks advisory, which specifically named Artex, Cairn, PentAGI, HexStrike, and Cyber Strike AI as weaponized agentic tooling) and RR-182 (UK AISI GPT-6.2 Astra "Zero Energy" cyber-range result)

## Related Cases
This incident is the clearest real-world substantiation to date of RR-177's warning that agentic AI tooling compresses attack timelines from hours/days to minutes, here applied against public-sector benefits infrastructure rather than enterprise IT. It is logged in both AI-Governance (the tooling/capability dimension) and Financial-Services (the benefits-payment-fraud dimension) per this program's dual-category convention for findings spanning both domains (cf. RR-177 itself, logged across AI-Governance and IT-OT-Threats).
