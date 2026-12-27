# Threat Intelligence Report — Federal Agency Breach Cluster (November 2026)

## Incident Details

| Field | Value |
|---|---|
| **Incident Cluster** | Three distinct federal-agency cybersecurity incidents disclosed within one reporting window, plus one unresolved cloud-configuration exposure |
| **Entities Affected** | FBI (NCIC); CIA / ODNI (OSINT analytical network); U.S. Treasury / FinCEN (BSA E-Filing System); Treasury subdomains (AWS EIP takeover) |
| **Disclosure Dates** | NCIC: breach discovered on/about 2026-11-20–21 (reported by CNN, confirmed via BleepingComputer 2026-11-21); CIA/ODNI: disclosed 2026-11-25; FinCEN: disclosed 2026-11-25; AWS EIP research: published 2026-11-25 |
| **CVE / Advisory** | None assigned — incident cluster, not a single technical vulnerability |

## Executive Overview
Within roughly one week, the United States' financial-intelligence unit (FinCEN), a federal law-enforcement data-sharing system (NCIC), and an intelligence-community OSINT platform (CIA/ODNI) each disclosed unauthorized-access or "cybersecurity incident" events. A fourth, related data point — independently discovered and unresolved since August 2026 — shows the Treasury Department itself has had exploitable AWS Elastic IP takeover exposure on five subdomains for months. Officials have stated the FBI and CIA incidents do not appear connected, and no link between the Treasury EIP finding and the FinCEN incident has been confirmed; this is logged as a correlated cluster because of its timing, its shared "federal counterparty" risk implication, and because the same wave was explicitly invoked in contemporaneous commentary as an example of AI-accelerated vulnerability discovery/exploitation outpacing patch cycles across both government and private infrastructure.

## 1. FBI National Crime Information Center (NCIC)
NCIC is the FBI-operated database used nationwide by law enforcement for wanted/missing-persons records, outstanding warrants, stolen vehicles and firearms, protective orders, and other criminal-justice records — used routinely during traffic stops and background checks. CNN reported (citing two people briefed on the investigation) that the FBI is investigating an apparent breach discovered in recent days; it is unclear when the intrusion occurred, how access was obtained, or whether data was exfiltrated. This is the FBI's second reported systems incident in two months: in September 2026 the ShinyHunters extortion group claimed to have breached FBI systems by exploiting an unpatched Oracle PeopleSoft zero-day against a third-party platform tied to the FBIJobs.gov recruitment site, an investigation that led to arrests of suspected ShinyHunters members, including a Canadian cybersecurity executive. No public evidence ties the NCIC incident to ShinyHunters or the earlier breach.

## 2. CIA / ODNI Open-Source Intelligence (OSINT) Network
Hackers breached an unclassified computer network used by the CIA and ODNI that supports open-source-intelligence analysis — aggregating internet data, social media content, commercial satellite imagery, and data purchased from private data brokers. U.S. officials stressed classified networks and critical intelligence capabilities were not affected. The New York Times reported that data belonging to other federal agencies may also have been exposed, though the full scope is unclear. Two sources told CNN that early indications suggest the intrusion may have originated in China, though investigators have not determined whether the Chinese government was directly involved. A person familiar with the matter told the Associated Press and Bloomberg the technical issue has since been resolved.

## 3. U.S. Treasury / FinCEN Bank Secrecy Act (BSA) E-Filing System
FinCEN carries statutory responsibility for detecting and preventing financial crime — money laundering, terrorist financing, tax evasion — through the Bank Secrecy Act regime, which requires financial institutions to file reports via the BSA E-Filing System. Following a "cybersecurity incident," Treasury proactively took a subset of FinCEN services offline and issued Order FIN-2026-R002 extending filing deadlines for affected businesses. No technical details of the intrusion vector have been publicly disclosed.

## 4. Treasury AWS Elastic IP (EIP) Takeover Exposure (Context Finding)
Independent of the above incidents, security researchers at Intruder Systems reported that they identified 28 likely AWS Elastic IP takeover opportunities by scanning dangling DNS records surfaced in public bug-bounty disclosures across 450,000 unique IP addresses over 48 hours — nearly half tied to government agencies, five specifically on U.S. Treasury Department subdomains. An EIP takeover occurs when an organization releases an AWS Elastic IP back into AWS's public pool without removing the DNS record still pointing to it; an attacker who claims that now-available IP controls what the trusted .gov subdomain serves, enabling convincing phishing, credential theft from any automation still configured to reach that address, or hosting a fraudulent "official" endpoint. Intruder reported the Treasury findings via bug bounty/Bugcrowd in August 2026; as of this report, Intruder's contact states the issues remain unresolved and marked unresolved in Bugcrowd, roughly 90+ days past disclosure. AWS's position, per the researchers, is that DNS record hygiene is the customer's responsibility, not the provider's, though AWS indicated it would consider limiting Elastic IP allocation volume and tightening abuse controls at the organization level.

## MITRE ATT&CK Mapping (where applicable)
- T1190 (Exploit Public-Facing Application) — plausible initial-access vector for NCIC/CIA-ODNI, unconfirmed
- T1584.001 (Compromise Infrastructure: Domains) — directly applicable to the AWS EIP/dangling-DNS takeover technique
- T1078 (Valid Accounts) — plausible for any of the three primary incidents pending technical disclosure

## Intelligence Source Links
- Security Boulevard (FinCEN): https://securityboulevard.com/2026/11/treasurys-fincen-unit-shuts-down-systems-due-to-cybersecurity-incident/
- Security Boulevard (CIA/ODNI): https://securityboulevard.com/2026/11/hackers-breach-unclassified-cia-and-odni-open-source-intelligence-system/
- BleepingComputer (NCIC): https://www.bleepingcomputer.com/news/security/fbi-reportedly-hacked-again-this-time-targeting-nationwide-police-database/
- HackRead (Treasury EIP/AWS takeover): https://hackread.com/researchers-take-over-5-us-treasury-subdomains/
- FinCEN order extending BSA filing deadlines: https://www.fincen.gov/sites/default/files/100/ORDER-FIN-2026-R002.pdf

## Risk Rating
**Critical** — concurrent compromise of federal financial-intelligence, law-enforcement, and intelligence-community systems within a single week, plus a confirmed, exploitable, and unresolved (90+ days) cloud-configuration weakness at the agency responsible for BSA enforcement.
