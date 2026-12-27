# Risk Assessment
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-11-30; GreyNoise attributes active abuse by the GT13 cluster against 22 organizations between 2026-10-17 and 2026-11-02 |
| Impact | 5 — Full system compromise/data breach | Unauthenticated remote code execution via forged administrator session; demonstrated use as a pivot/relay point into further victim infrastructure |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Cryptographic hygiene in third-party/open-source components:** HFS's use of a non-cryptographic PRNG for a security-critical function (session-token signing) is a design-level flaw that organizations running the software have no way to detect without a code-level security review — reinforcing the need for SBOM/dependency review of self-hosted file-sharing tools, not just mainstream enterprise software.
- **Internet exposure of file-sharing infrastructure:** Over 900 HFS instances are internet-reachable per Shadowserver; any organization running HFS without network-level access restriction is exposed regardless of patch status until upgraded.
- **Forensic triage readiness:** CISA flagged this CVE for mandatory forensic triage under BOD 26-04, meaning FCEB entities must also determine whether compromise already occurred, not just patch going forward — a capability gap for organizations without pre-built forensic collection procedures for this asset class.
- **Relay/pivot detection:** The GT13 campaign used compromised HFS servers as relay infrastructure rather than a final objective, meaning organizations scanning only for "is my HFS server compromised" may miss that a compromised instance is being used to attack a third party's infrastructure (in this case, Check Point management servers).

## Residual Risk
Residual risk remains **Critical** until all internet-facing HFS instances are upgraded to 3.2.1 or later and network exposure is restricted. Post-patch residual risk drops to Low-Medium, contingent on completing BOD 26-04 forensic triage to rule out pre-patch compromise — the forged-admin-cookie attack leaves limited forensic evidence by design, so triage should include a conservative assumption of compromise for any internet-exposed instance that cannot be definitively cleared.
