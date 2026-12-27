# Business Impact Analysis
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE

## Illustrative Scenario
A mid-size telecommunications provider operating Cisco BroadWorks to deliver hosted voice/UC services to roughly a dozen enterprise customers experiences the credential-theft pattern described in this case.

## Business Impact Dimensions

| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | System identity private key and SSL credential sets disclosed — enables impersonation of the platform to downstream systems and tenants |
| **Integrity** | High | Stolen credentials could be used to forge trusted communications or manipulate provisioning data on behalf of the compromised identity |
| **Availability** | Moderate | XXE itself is primarily a disclosure vector, not a direct availability attack, but incident response (credential rotation across all affected tenants) typically requires planned service interruption |
| **Regulatory** | High | A telecom operator with downstream enterprise tenants likely triggers breach-notification obligations in multiple jurisdictions depending on tenant data residency; multi-tenant blast radius multiplies notification scope |
| **Reputational** | High | Carrier-level credential compromise affecting 13 downstream organizations is the kind of multi-tenant blast-radius incident that draws sustained industry and regulator attention |
| **Financial** | High | Incident response, forced credential rotation across all 13+ downstream tenants, and potential contractual/SLA remediation obligations to those tenants |

## Maximum Tolerable Downtime (MTD)
For the provisioning service itself: 4–8 hours (emergency patch + credential rotation window). For downstream-tenant credential rotation: extends over days given the number of affected organizations and the coordination required across tenants that do not control the underlying infrastructure.

## Recovery Priority
1. Patch/disable external entity resolution on the OCI XML Parser (immediate).
2. Rotate the system identity private key and all recovered SSL credential sets (immediate, before full confidence the attacker no longer has access).
3. Notify and coordinate credential rotation with all 13 downstream tenant organizations (within the CISA 2026-11-24 window where feasible).
4. Review provisioning-server network exposure (the unauthenticated directory listing Malbear identified) and restrict management-plane access.
