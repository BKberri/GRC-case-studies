# 2026-11-CISA-KEV-Cisco-BroadWorks-XXE
**Date:** 2026-11-16 | **Source:** CISA KEV / Cisco PSIRT / Malbear Labs ("Operation Snowball") | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Cisco BroadWorks is a carrier-grade unified communications platform used by telecommunications providers worldwide to deliver hosted voice, messaging, and collaboration services to enterprise customers. CVE-2026-20320 is an XML External Entity (XXE) reference weakness (improper restriction of XML external entity reference) in the Open Client Interface (OCI) XML Parser, which is reached through the OCI-P (Open Client Interface – Provisioning) service. Cisco's advisory states that external entity resolution is allowed by default, meaning an unauthenticated, remote attacker can submit a crafted XML request to the provisioning interface and read sensitive configuration information from the host. CISA added the CVE to the Known Exploited Vulnerabilities catalog on 2026-11-10, confirming active exploitation, and set a federal remediation deadline of 2026-11-24 under Binding Operational Directive (BOD) 26-04. Independent of CISA's own listing, security research firm Malbear Labs published a detailed writeup ("Operation Snowball") attributing active exploitation of this flaw to a Chinese-speaking threat actor who combined it with a jailbroken DeepSeek Flash AI model to automate reconnaissance and exploitation against a European telecommunications provider and thirteen downstream organizations that relied on that provider's data centers and cloud infrastructure. Malbear reports the attacker recovered the BroadWorks system identity private key, three SSL credential sets, and three additional private keys — a credential-compromise outcome with a blast radius extending well beyond the initially compromised telecom operator, into every downstream tenant whose services depended on those credentials.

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
- **CVE/Advisory ID:** CVE-2026-20320 (CISA KEV)
- **CVSS Score:** Not published by Cisco or NVD as of this report; CISA's KEV listing requires neither a CVSS score nor a specific severity tier to qualify, and treats confirmed active exploitation as the controlling factor.
- **Affected Technology:** Cisco BroadWorks — OCI XML Parser / OCI-P (Open Client Interface – Provisioning) service, reached via the BroadWorks XSP (eXtended Services Platform); Malbear Labs separately reports the BroadWorks Provisioning Server was reachable through an unauthenticated directory listing at the target environment.
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001:2022, CIS Controls v8, MITRE ATT&CK
- **Exploitation Status:** Actively exploited in the wild (CISA KEV, added 2026-11-10). Third-party attribution (Malbear Labs, "Operation Snowball") ties exploitation to a Chinese-speaking threat actor using a jailbroken DeepSeek Flash AI model for automated exploitation — attributed by a private research firm, not confirmed by CISA.
- **CISA Remediation Due Date:** 2026-11-24 (per BOD 26-04)
- **Ransomware campaign use:** Not confirmed either way in CISA KEV or public reporting reviewed.

## Related Cases
This is the first telecommunications-carrier-infrastructure finding logged by this program with a documented AI-assisted exploitation chain (an attacker-operated jailbroken LLM used to automate reconnaissance/exploitation rather than an AI product itself being the vulnerable component) — a distinct AI-governance-adjacent pattern from this program's prior AI-platform-vulnerability findings (e.g., `../AI-Governance/2026-10-Vendor-Advisory-LiteLLM-SupplyChainCompromise`). Logged single-category to IT-OT-Threats because the vulnerable asset is carrier telecom infrastructure; the AI-assisted-attacker angle is carried in this week's Executive Report AI Governance Watch narrative rather than as a second case-study folder, consistent with this program's practice of reserving dual-category bundling for cases where the AI product itself is the vulnerable or governed asset.
