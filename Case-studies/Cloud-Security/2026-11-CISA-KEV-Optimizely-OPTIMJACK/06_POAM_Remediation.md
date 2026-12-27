# Plan of Action & Milestones (POA&M)
## Optimizely "OPTIMJACK" Script Compromise (CVE-2026-132224)
**Date Opened:** 2026-11-30 | **Source:** CISA KEV | **Risk Rating:** High | **Target Closure:** 2026-12-14

## POA&M Table
| Item ID | Weakness / Finding | Affected System | Control Reference | Responsible Role | Planned Action | Milestone 1 | Milestone 2 | Milestone 3 | Target Date | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| POA-202611-005 | Unconfirmed whether organization uses Optimizely and, if so, on which pages | Web platform / marketing technology stack | SA-9, CIS 16.4 | Web/Marketing Engineering | Confirm vendor usage and page scope; check for IOCs during the disclosed exposure window | 2026-12-02: Confirm vendor relationship and embed locations | 2026-12-05: Review logs/WAF data for anomalous script behavior during exposure window | — | 2026-12-05 | Open |
| POA-202611-006 | No maintained inventory of third-party scripts on payment/sensitive pages | Payment and checkout pages | PCI DSS 6.4.3, CIS 16.4 | Security Engineering / PCI Compliance | Build and authorize a complete third-party script inventory for all payment-adjacent pages | 2026-12-08: Complete inventory | 2026-12-12: Obtain formal business-justification sign-off per 6.4.3 | — | 2026-12-12 | Open |
| POA-202611-007 | No change/tamper-detection mechanism for payment-page scripts | Payment and checkout pages | PCI DSS 11.6.1 | Security Engineering | Deploy a script/header change-detection mechanism on all payment pages per a defined (at minimum weekly) cadence | 2026-12-10: Select and configure tooling | 2026-12-14: Confirm detection fires on a test change | — | 2026-12-14 | Open |

## Remediation Narrative
Begin by confirming whether Optimizely is in use at all and precisely where (POA-202611-005) — this determines whether any further action is urgent or informational. Regardless of the outcome, use this incident to close the standing control gap it exposes: build and formally authorize a third-party script inventory specifically for payment and other sensitive pages (POA-202611-006), satisfying PCI DSS 6.4.3's requirement that every such script be justified by documented business need, and deploy an ongoing change/tamper-detection mechanism (POA-202611-007) so that any future unauthorized substitution — whether at Optimizely or any other embedded third-party script provider — is caught within the assessment cadence rather than discovered via public incident reporting.

## Compensating Controls
Until the inventory and detection mechanism are in place, apply a Content Security Policy restricting third-party script origins on payment pages to the minimum necessary set, and monitor payment-processor fraud/chargeback signals for any anomalous spike that could indicate undetected skimming activity.

## Verification & Closure Criteria
Closure requires: (1) confirmed vendor-usage scope and IOC review complete, (2) a signed-off third-party script inventory covering all payment-adjacent pages, and (3) a functioning, tested change/tamper-detection mechanism operating on the defined cadence.
