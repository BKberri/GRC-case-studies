# Business Impact Analysis
## 2026-12-Incident-AgenticAI-StateUnemploymentFraud

## Illustrative Scenario
Any organization operating a claims-, benefits-, or payment-redirect-processing workflow where claimant/customer identity and banking details can be changed through a self-service online portal — most directly state government benefits agencies, but structurally comparable to insurance claims processing, payroll self-service portals, and financial-services account-management systems.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | High | Claimant identity data (names, SSNs where applicable, contact details) is exposed to manipulation via automated high-volume claim filing and account-detail changes |
| **Integrity** | Severe | Banking-detail changes applied by an attacker directly redirect payment flows — the core integrity failure in this incident class |
| **Availability** | High | Multiple states took portals offline defensively, directly disrupting legitimate claimants' ability to file or manage claims |
| **Regulatory** | High | State benefits agencies face public-records, privacy, and program-integrity reporting obligations; a confirmed federal criminal investigation (DOL OIG) raises the regulatory and public-accountability stakes significantly |
| **Reputational** | High | Public-sector service disruption affecting vulnerable claimant populations draws sustained media and legislative scrutiny, as evidenced by the breadth of press coverage this incident has already generated |
| **Financial** | High | Direct fraud losses from redirected benefit payments, plus incident response, portal-hardening, and claimant-remediation costs across every affected state |

## Maximum Tolerable Downtime (MTD)
Varies by state; several states prioritized taking portals fully offline (accepting availability loss) over continued exposure to in-progress fraud, indicating integrity/fraud-prevention was weighted above availability in this incident — a defensible posture for benefit-payment-redirect risk specifically, though not appropriate for every service.

## Recovery Priority
1. Confirm which claimant accounts had email or banking-detail changes during the attack window and flag them for manual re-verification before any pending payment is released.
2. Restore portal availability only after implementing step-up verification (out-of-band confirmation, hold periods) for post-filing contact/banking-detail changes.
3. Review automated claim-filing and account-update logs for timing/volume patterns consistent with agentic-tooling automation (burst timing, non-human request intervals).
4. Coordinate with DOL OIG's investigation and any peer-state information sharing to confirm whether the same tooling/actor affected multiple jurisdictions.
5. Evaluate detection and alerting thresholds against machine-speed attack timelines rather than human-paced abuse baselines going forward.
