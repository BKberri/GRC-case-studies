# Business Impact Analysis
## Optimizely "OPTIMJACK" Script Compromise (CVE-2026-132224)

## Illustrative Organization Profile
A mid-size e-commerce or media organization running Optimizely Web Experimentation for A/B testing on marketing and, in some configurations, checkout-adjacent pages.

## Impact Assessment
| Impact Category | Description | Severity |
|---|---|---|
| Financial | Payment-card skimming on any affected checkout-adjacent page creates direct card-fraud liability and potential PCI-DSS non-compliance exposure | High |
| Operational | Incident response requires auditing every page where the Optimizely snippet is embedded, not just a single system, to scope the exposure window | Medium-High |
| Reputational | Customer-facing brands named in public reporting (BBC, CNN, Zoom, HSBC) face direct reputational association with the incident regardless of fault | High |
| Regulatory/Legal | PCI-DSS assessors will specifically ask about third-party payment-page script inventory and monitoring (Req. 6.4.3/11.6.1) at next assessment; state breach-notification laws may apply if card data was actually captured | High |
| Data | Payment-card data and cryptocurrency transaction data are the highest-sensitivity categories exposed; iOS exploit-kit delivery additionally risks mobile-device compromise for visitors | High |

## Recovery Objectives
| Objective | Target |
|---|---|
| RTO (Recovery Time Objective) | 24–48 hours to confirm Optimizely usage scope and remove/replace the script if compromise cannot be ruled out |
| RPO (Recovery Point Objective) | Last known-good script version/hash prior to the reported exposure window |
| MTTR (Mean Time to Recover) | 1–2 weeks including full page-inventory audit, PCI scope reassessment, and card-brand notification if skimming is confirmed on payment pages |

## Regulatory Exposure
Organizations with payment-card data in scope must assess whether PCI-DSS Requirement 6.4.3 (authorized payment-page script inventory) and 11.6.1 (change/tamper detection) were satisfied during the exposure window; a finding of non-compliance independent of actual card-data theft is itself a reportable gap at the next assessment. If card data was confirmed captured, card-brand notification and state breach-notification obligations apply on their standard timelines.

## Business Continuity Considerations
Maintain a content-security-policy (CSP) baseline restrictive enough to flag unexpected third-party script behavior, and treat any SaaS vendor serving dynamic, frequently-updated script content on sensitive pages as requiring continuous monitoring rather than one-time vendor security review at onboarding.
