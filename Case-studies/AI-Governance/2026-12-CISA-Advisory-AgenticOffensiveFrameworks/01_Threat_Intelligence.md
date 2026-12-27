# Threat Intelligence Report
## 2026-12-CISA-Advisory-AgenticOffensiveFrameworks
**Date:** 2026-11-30 | **Source:** CISA/FBI Joint Advisory | **Severity:** Critical | **Category:** AI-Governance / IT-OT-Threats

## Executive Overview
CISA, the FBI, and the Canadian Centre for Cyber Security jointly published "Defending Against Malicious Use of Agentic Offensive Frameworks," confirming that cyber threat actors are operationalizing LLM-driven, autonomous offensive tooling — Agentic Offensive Frameworks (AOFs) — to increase the speed and scale of intrusions relative to traditional, human-paced campaigns. The advisory is explicit that AOFs do not introduce new tactics, techniques, and procedures (TTPs) or new vulnerabilities; they automate the TTPs and vulnerabilities defenders already know, executing them faster and against more targets simultaneously.

## Technical Details

### Named Frameworks
- **ARTEX** — described by Microsoft (2026-11-06 blog, "ARTEX abuse expands as cybercriminals target financial sector") and Google Cloud Threat Intelligence ("ARTEX and Friends: Enter Agentic Offensive Frameworks") as an autonomous penetration-testing framework now being abused for criminal intrusion; FBI issued a dedicated Flash report, "Threat Overview of ARTEX Autonomous Penetration Testing Framework" (IC3, 2026-11-13).
- **Cairn, PentAGI, HexStrike** — additional AOF tooling named in the advisory; not independently detailed in sources reviewed for this report beyond the advisory's own listing.
- **Cyber Strike AI** — named in the advisory; independently corroborated by Microsoft's 2026-12-02 report of an AI-assisted actor using this tooling to deploy web shells on three ISP servers in approximately 13 minutes, within days of the advisory's publication.

### Observed Impact
As of November 2026, CISA states it "has observed and responded to numerous incidents involving AOFs" across:
- Federal Civilian Executive Branch (FCEB) agencies
- State, local, tribal, and territorial (SLTT) governments
- Critical infrastructure organizations

### Why This Changes Risk Calculus, Not Just Tooling
The advisory's central technical point is that AOFs compress the attacker's intrusion timeline (reconnaissance through impact) from the hours-to-days a human operator needs down to minutes, while simultaneously letting one actor pursue many more targets and attack paths in parallel. Defense-in-depth fundamentals remain the correct response, but the margin for delayed patching, delayed detection, or delayed incident response has shrunk accordingly — the Microsoft ISP case (web shells in ~13 minutes) is a direct, dated illustration of the new timeline.

### Exploitation Status
Confirmed active use against FCEB, SLTT, and critical infrastructure targets as of November 2026; not a theoretical or proof-of-concept advisory.

## Intelligence Source Links
- CISA/FBI Advisory: https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
- FBI Flash (IC3), ARTEX Threat Overview: https://www.ic3.gov/CSA/2026/261113.pdf
- Canadian Centre for Cyber Security advisory: https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks
- NCSC-UK alert: https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks
- Google Cloud Threat Intelligence blog: https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
- Microsoft Security blog (ARTEX/financial sector, 2026-11-06): https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/
- Federal News Network, "CISA responding to 'numerous' AI-driven cyber incidents" (2026-12): https://federalnewsnetwork.com/cybersecurity/2026/12/cisa-responding-to-numerous-ai-driven-cyber-incidents/
- SecurityWeek, "Federal agencies targeted in AI-assisted attacks as CISA, FBI release guidance": https://securityweek.com/federal-agencies-targeted-in-ai-assisted-attacks-as-cisa-fbi-release-guidance
