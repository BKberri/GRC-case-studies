# Control Mapping
## Federal Agency Breach Cluster (November 2026)

## Applicable Frameworks
Dual track: standard IT/Cloud (NIST CSF 2.0, NIST 800-53, ISO 27001, CIS Controls v8) for the technical/cloud-configuration dimension (AWS EIP takeover), plus financial-services regulatory framework (GLBA, SEC Cybersecurity Rules, NYDFS Part 500) for the counterparty/regulatory-dependency dimension affecting BSA-obligated institutions.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST CSF 2.0 | GV.SC-07 | Supply chain risk identified, assessed, managed | Federal regulatory-filing and law-enforcement-data dependencies are rarely modeled as supply-chain risk | Gap (industry-wide) |
| NIST CSF 2.0 | ID.AM-04 | External information systems catalogued | Organizations should catalogue dependency on FinCEN/NCIC/federal systems availability | Gap (industry-wide) |
| NIST 800-53 Rev 5 | SR-6 | Supplier Assessments and Reviews | Regulatory-filing infrastructure not typically assessed as a "supplier" with a continuity profile | Gap |
| NIST 800-53 Rev 5 | SC-7 | Boundary Protection | Directly applicable to the Treasury AWS EIP/dangling-DNS exposure itself | Gap (at Treasury; informative for any org running dynamic cloud IP infrastructure) |
| NIST 800-53 Rev 5 | CM-8 | System Component Inventory | Decommissioned cloud resources (released Elastic IPs) require inventory removal alongside DNS record cleanup | Gap (at Treasury; broadly applicable lesson) |
| ISO 27001 | A.5.19 | Information security in supplier relationships | Extend definition of "supplier" to mandatory regulatory counterparties for contingency purposes | Gap |
| CIS Controls v8 | Control 3 | Data Protection | Applicable to organizations' own handling of any law-enforcement/OSINT-adjacent data during the exposure window | Partial |
| GLBA Safeguards Rule | — | Administrative, technical, physical safeguards | Institutions should document how this incident was assessed against their own Safeguards Rule risk assessment | Institution-dependent |
| SEC Cybersecurity Rules | Item 1.05 (8-K) | Material incident disclosure | Not directly triggered for regulated entities by this federal-side incident unless it independently causes a material impact at the filer | Monitor |
| NYDFS Part 500 | — | Third-party service provider risk assessment | NY-regulated entities should consider whether their TPRM framework's definition of "third party" needs to explicitly address regulatory-filing-system dependency | Gap |

## Control Narrative
The most exportable, directly actionable control lesson in this cluster is the AWS Elastic IP takeover technique affecting Treasury subdomains: any organization that allocates and later releases AWS Elastic IPs must treat DNS record removal as a mandatory step in the decommissioning runbook (CM-8), not an optional cleanup task, and should periodically audit its own DNS zone files for records pointing at IP addresses the organization no longer controls (SC-7). This is a cheap, well-understood control gap — Intruder's own commentary notes remediation is "as simple as removing a DNS record" — and the fact that a federal agency left it open for 90+ days after disclosure is itself a useful internal-audit talking point: documented low-complexity findings still require an SLA and tracked closure, regardless of organizational size or resourcing. The second control lesson is governance-level: GRC programs with AML/BSA obligations should formally extend their supply-chain/third-party risk taxonomy (SR-6, GV.SC-07, A.5.19) to explicitly name dependency on federal regulatory-filing and law-enforcement-data infrastructure, with a documented contingency posture, rather than treating government-system availability as an implicit, unexamined assumption.
