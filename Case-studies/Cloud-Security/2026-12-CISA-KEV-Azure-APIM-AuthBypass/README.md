# 2026-12-CISA-KEV-Azure-APIM-AuthBypass
**Date:** 2026-12-04 | **Source:** Microsoft MSRC; CISA KEV (added 2026-12-04) | **Category:** Cloud-Security | **Risk Rating:** Critical

## Summary
Microsoft Azure API Management (APIM) — the control-plane service organizations use to publish, secure, and govern APIs across their Azure estate — contains a critical incorrect-authorization vulnerability (CVE-2026-139934, CVSS 9.8) affecting APIM Classic instances. An unauthenticated remote attacker can send specially crafted requests to perform unauthorized administrative operations, explicitly including secrets-management operations. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-12-04 with a forensic-triage requirement under BOD 26-04 and an FCEB remediation deadline of 2026-12-07. Microsoft's own guidance goes beyond patching: affected organizations must also rotate credentials and secrets exposed through APIM and investigate for unexpected activity, which signals Microsoft's own assessment that exploitation may already have resulted in credential compromise, not merely unauthorized access.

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
- **CVE/Advisory ID:** CVE-2026-139934 (CISA KEV, added 2026-12-04; MSRC advisory)
- **CVSS Score:** 9.8 (CVSS 3.1) — Critical
- **Affected Technology:** Microsoft Azure API Management (APIM), Classic instances
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited; CISA KEV-listed 2026-12-04; forensic triage required (BOD 26-04)
- **CISA Remediation Due Date:** 2026-12-07 (FCEB agencies)
- **Required Action Beyond Patching:** Microsoft's own guidance requires rotating credentials/secrets managed through affected APIM instances and investigating for unexpected activity on systems and services those credentials grant access to

## Related Cases
This is this program's highest-priority category of finding per its own standing triage rule — an identity/authorization-plane flaw in a core Azure management service, directly comparable to prior cloud control-plane findings this program has logged (Azure Cosmos DB cross-tenant escape, AWS IAM multi-tenant batch, VMware vCenter). The requirement to rotate secrets rather than simply patch reflects the same "assume compromise of anything the flaw could reach" posture this program applied to the Storm-3168 and vCenter cases.
