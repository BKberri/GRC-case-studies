# Business Impact Analysis: Mitel MiCollab AWV Component — Five-CVE Chain

## Scope

This BIA addresses the business impact of exploitation of the Mitel MiCollab AWV component vulnerability chain (CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323, CVE-2026-133324) on organizations running affected MiCollab deployments (version 10.3.0.18 or earlier).

## Affected Business Functions

- **Unified communications (voice, video, messaging, presence):** Primary function hosted by MiCollab; a successful chain compromise could disrupt or intercept these services organization-wide.
- **External/partner conferencing:** AWV is the component most likely to be internet-facing precisely because it serves external meeting participants, making this the most exposed attack surface in typical deployments.
- **Downstream telephony/PBX integration:** MiCollab's trust relationships with connected telephony infrastructure mean a compromised AWV component could become a pivot into voice systems, directory services, or SIP trunking.

## Impact Categories

| Category | Assessment |
|---|---|
| **Confidentiality** | High — command execution exposes call metadata, directory information, conferencing credentials, and any data reachable from the compromised host |
| **Integrity** | High — CVSS 10.0 entry (CVE-2026-133323) permits arbitrary command execution; attacker can modify system configuration or plant persistent access |
| **Availability** | High — command-injection and file-upload primitives both support denial-of-service against conferencing/collaboration services |
| **Regulatory/Compliance** | Moderate-to-High for regulated sectors (healthcare, financial services, government) where UC platforms carry PHI/PII in call records, chat logs, or recorded conferences subject to HIPAA, GLBA, or similar obligations |
| **Reputational** | Moderate — a visible outage or breach of collaboration infrastructure affects both internal operations and external partner/customer trust where AWV serves customer-facing meetings |

## Recovery Time Objective (RTO) / Recovery Point Objective (RPO) Considerations

Unified-communications outages have a compressed tolerance window relative to many back-office systems because they are often in the critical path for incident response, customer support, and day-to-day coordination — ironically including coordination of the organization's own response to a security incident if MiCollab is the primary collaboration tool. Organizations should treat an MiCollab AWV compromise as a priority-one incident requiring isolation and patching ahead of routine change-management cycles, per the CISA BOD 26-04 remediation due dates (2026-11-28 for the three highest-risk CVEs).

## Dependencies

- Patch validation and deployment typically requires a brief maintenance window; organizations should weigh the operational cost of a planned, brief AWV outage against the continuous exposure of an unpatched, internet-facing conferencing component already confirmed under active exploitation.
