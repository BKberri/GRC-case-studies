# Risk Assessment
## 2026-12-CISA-KEV-Azure-APIM-AuthBypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-12-04 with forensic triage required under BOD 26-04 |
| Impact | 5 — Full system compromise/data breach | Unauthenticated access to administrative and secrets-management operations on a core API governance control plane, with downstream blast radius to any backend service whose credentials pass through APIM |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Authorization model for API management control planes:** The flaw is a pure authorization defect — the control plane failed to correctly verify caller identity/permissions before performing administrative actions, independent of any customer misconfiguration.
- **Secrets stored or brokered in API gateway layers:** Organizations that treat APIM purely as a routing/governance layer, rather than as a secrets-adjacent system requiring the same protection as a secrets manager, likely lack monitoring for anomalous secrets-management API calls.
- **Downstream credential blast radius mapping:** Few organizations maintain an up-to-date map of which backend credentials are reachable through a given APIM instance, making Microsoft's "investigate unexpected activity on systems and services they grant access to" guidance difficult to execute quickly without that mapping already in place.
- **Patch/mitigation cadence for cloud-native control-plane services:** Unlike on-premises software, Microsoft may deploy platform-side mitigations directly; customer-side action is still required (secrets rotation, activity review) even when the underlying service-side flaw is fixed by the provider.

## Residual Risk
Residual risk remains **Critical** until all affected credentials and secrets managed through impacted APIM instances are rotated and downstream systems are reviewed for unexpected activity. Residual risk cannot be reduced to Medium on the strength of Microsoft's platform-side mitigation alone — the customer-side secrets-rotation and investigation steps are necessary because the flaw already permitted unauthorized secrets-management operations, meaning compromise of specific credentials cannot be ruled out without direct verification.
