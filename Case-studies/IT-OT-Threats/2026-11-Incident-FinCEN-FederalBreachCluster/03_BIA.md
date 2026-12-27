# Business Impact Analysis
## Federal Agency Breach Cluster (November 2026)

## Illustrative Organization Profile
A mid-size regional bank with BSA/AML reporting obligations to FinCEN, routine law-enforcement data-sharing touchpoints via its fraud and compliance program, and standard reliance on federal .gov infrastructure (benefits verification, regulatory lookups, compliance confirmations) as a trusted channel.

## Impact Assessment
| Impact Category | Description | Severity |
|---|---|---|
| Regulatory/Compliance | BSA filing-deadline extensions announced by FinCEN create a short-term compliance accommodation, but institutions must track and document reliance on Order FIN-2026-R002 rather than assume indefinite leniency | High |
| Operational | If internal AML/fraud workflows depend on timely BSA e-filing or law-enforcement data cross-checks, any FinCEN or NCIC-adjacent degradation creates a workflow backlog that must be manually tracked and reconciled once systems are restored | Medium-High |
| Reputational | Limited direct reputational exposure to the regulated entity itself (this is a government-side incident), but institutions should be prepared for customer or examiner questions about how the organization's own controls responded during the disruption window | Medium |
| Third-Party/Trust | The Treasury AWS EIP takeover finding specifically elevates risk for any automated process (compliance verification tools, webhook integrations, scheduled data pulls) that resolves a Treasury or other federal .gov subdomain and trusts its response without independent verification | High |
| Data Integrity | If an organization's fraud/AML decisioning logic weights law-enforcement or OSINT-adjacent data sources affected by the NCIC or CIA/ODNI incidents, decisions made during the exposure window may warrant a documented integrity review | Medium |

## Recovery Objectives
| Objective | Target |
|---|---|
| RTO (Recovery Time Objective) | Not directly applicable (government-side incident) — institution-side objective is same-day identification of any BSA filing or law-enforcement-data workflow affected |
| RPO (Recovery Point Objective) | Last successfully confirmed BSA filing submission prior to the 2026-11-25 FinCEN disruption |
| MTTR (Mean Time to Recover — institution side) | 1–2 business days to document affected filings, confirm Order FIN-2026-R002 applicability, and resume normal filing cadence once FinCEN confirms full restoration |

## Regulatory Exposure
Institutions relying on BSA E-Filing should document their reliance on FinCEN's published extension order (FIN-2026-R002) in their own compliance file in case of later examiner inquiry. No new regulatory obligation is created directly by this incident cluster for regulated entities; the exposure is indirect — operational continuity risk and a reminder that AML/BSA program continuity planning should explicitly address "what if the regulator's own filing system is unavailable" as a scenario, which most institutions' business continuity plans do not currently enumerate.

## Business Continuity Considerations
Add "FinCEN/BSA E-Filing System unavailability" and "federal law-enforcement data-source degradation" as named scenarios in AML/BSA and fraud-program continuity plans, with a documented manual fallback process and a record-keeping procedure for any filings delayed under a published regulatory extension order. Treat any unsolicited communication purporting to come from a federal .gov domain during a publicized incident window (such as this one) with heightened verification, given the demonstrated AWS EIP takeover technique against federal subdomains.
