# Threat Intelligence Report
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE
**Date:** 2026-11-16 | **Source:** Cisco PSIRT (August 2026 advisory); CISA KEV (added 2026-11-10); Malbear Labs "Operation Snowball" (third-party attribution) | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
Cisco BroadWorks is carrier-grade software that telecommunications and managed-service providers run to deliver hosted voice, unified communications, and collaboration services to enterprise end customers at scale. CVE-2026-20320 is an XML External Entity (XXE) weakness in the Open Client Interface (OCI) XML Parser, reached through the OCI-P provisioning service. Because external entity resolution is allowed by default in the affected configuration, an unauthenticated remote attacker who can reach the provisioning interface can submit crafted XML and cause the parser to resolve external entities, disclosing sensitive configuration and credential material from the host. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-11-10, setting a federal civilian remediation deadline of 2026-11-24 under BOD 26-04. Independently, Malbear Labs published "Operation Snowball," attributing exploitation to a Chinese-speaking threat actor who paired the XXE flaw with a jailbroken DeepSeek Flash model to automate the attack against a European telecom provider and thirteen downstream tenant organizations.

## Technical Details

### Primary Finding — CVE-2026-20320 (KEV, actively exploited)
- **CVSS Score:** Not published by Cisco or NVD as of this report.
- **Affected Vendor/Product/Version:** Cisco BroadWorks — OCI XML Parser (OCI-P service); exposed via the BroadWorks XSP (eXtended Services Platform). Cisco's advisory does not specify a bounded version range in public reporting reviewed; treat all BroadWorks deployments with default external-entity resolution enabled as in scope pending confirmation against the vendor's own advisory.
- **Vulnerability Type:** Improper Restriction of XML External Entity Reference (XXE) — CISA KEV field. The OCI XML Parser resolves external entities by default rather than disabling them, a classic XXE misconfiguration.
- **Exploitation Status:** Actively exploited in the wild per CISA KEV listing (added 2026-11-10).
- **Threat Actor Attribution:** Malbear Labs ("Operation Snowball") attributes exploitation to a Chinese-speaking threat actor; this is third-party attribution, not confirmed by CISA, and should be treated accordingly in any downstream reporting.
- **MITRE ATT&CK Technique IDs:** T1190 (Exploit Public-Facing Application), T1552.001 (Unsecured Credentials: Credentials In Files — consistent with the private-key/SSL-credential theft reported), T1588.002 (Obtain Capabilities: Tool — the jailbroken AI model used to automate exploitation)
- **CISA Remediation Due Date:** 2026-11-24

### Exploitation Narrative (per Malbear Labs, third-party, unconfirmed by CISA)
Malbear Labs reports the BroadWorks Provisioning Server at the targeted environment was separately reachable through an unauthenticated directory listing, which the attacker used in combination with the XXE flaw against the OCI-P service. The attacker's tooling incorporated a jailbroken DeepSeek Flash AI model to automate reconnaissance and exploitation steps. The attack recovered the BroadWorks system identity private key, three SSL credential sets, and three additional private keys from a European telecommunications provider. Because the targeted provider hosted data center and cloud infrastructure for thirteen downstream organizations, the credential compromise carries blast radius beyond the initially compromised operator — any of those thirteen tenants whose services relied on the stolen credentials are potentially exposed to impersonation, session hijacking, or further lateral compromise.

## Affected Technology Context
BroadWorks sits in the same high-leverage infrastructure tier as other telecom/VoIP control-plane software this program has previously logged (see `2026-07-CISA-KEV-Adobe-ColdFusion` for a comparable carrier-adjacent blast-radius pattern): a single compromised instance governs service delivery and credential material for every downstream tenant the operator serves, not just the operator itself. XXE-class flaws in XML-based provisioning interfaces are a recurring weakness class in carrier/telecom OSS/BSS tooling because provisioning protocols are frequently XML-based and legacy parser configurations default to permissive entity resolution.

## AI-Assisted Exploitation — Program Note
This is the first case this program has logged where a threat actor's own attack tooling (rather than a vulnerable AI product) incorporates a jailbroken generative AI model to automate exploitation. This is a distinct governance pattern from prior AI-platform-vulnerability findings in this program (e.g., LiteLLM supply-chain compromise, GPUStack admin bypass — see `../AI-Governance/`) where the AI product itself was the vulnerable asset. Here, AI is the attacker's tool, not the target — a pattern CISOs should track separately in AI-risk reporting, since it does not require any AI adoption by the victim organization to be relevant to them.

## Intelligence Source Links
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- BleepingComputer: https://www.bleepingcomputer.com/news/security/cisa-flags-cisco-broadworks-flaw-as-actively-exploited-in-attacks
- Malbear Labs "Operation Snowball" (third-party attribution; not independently verified by this program beyond the BleepingComputer summary)
