# Risk Assessment
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 - Actively exploited in wild | CISA KEV-listed 2026-11-20 based on evidence of active exploitation |
| Impact | 5 - Full system compromise/data breach | Unauthenticated remote root command execution on an edge-facing collaboration gateway |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Session/cookie handling:** Failed - persistent cookies combined with unvalidated client certificates in clustered TLS configurations allow a cookie holder to execute commands as root.
- **Patch cadence for edge-facing infrastructure:** At risk - the month-long gap between original disclosure (2026-10-21, "not aware of exploitation") and KEV listing (2026-11-20, "actively exploited") underscores that edge devices without confirmed early exploitation can still accumulate real-world risk during the patch-deferral window.
- **Network exposure:** Expressway is intentionally internet-facing by design (firewall traversal for remote collaboration), meaning this control-plane-adjacent flaw is reachable from outside the perimeter by definition - there is no network-segmentation compensating control available the way there would be for a purely internal system.
- **Classification discrepancy:** CISA/national-CERT labeling of this CVE as "hard-coded credentials" versus Cisco's own "persistent cookie / certificate validation" description is a data-quality caveat worth flagging for any automated vulnerability-management tooling keyed off the KEV classification field rather than the vendor advisory text.

## Residual Risk
Residual risk remains **Critical** for any unpatched, clustered Expressway deployment with no interim workaround available. Post-patch residual risk drops to Low-Medium, contingent on confirming no pre-patch exploitation occurred via available Expressway logs.
