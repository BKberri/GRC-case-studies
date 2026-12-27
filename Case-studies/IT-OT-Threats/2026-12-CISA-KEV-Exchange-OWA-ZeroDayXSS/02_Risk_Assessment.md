# Risk Assessment
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-12-08; federal remediation deadline (2026-12-10) already passed with no patch available |
| Impact | 4 — Significant data exposure | Session-level compromise of OWA mailboxes (read/send mail as the victim) rather than server-level RCE; still enables credential harvesting, internal phishing pivoting, and mail-based data exposure |
| Risk Score | 20 | Likelihood (5) x Impact (4) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **No vendor patch available:** Standard patch-management SLAs cannot close this gap; the only controls available are interim mitigations with documented functional side effects (broken OWA printing/inline images) and coverage gaps (IE/Edge-IE-mode sessions unprotected).
- **Legacy Exchange versions permanently exposed:** Organizations still running Exchange 2016/2019 (out of support) have no mitigation path beyond EOMT and face standing exposure that will not be resolved by any future patch for those versions.
- **EM Service dependency on build currency:** The automatic mitigation path requires both the EM Service being enabled and the server running June 2026 CU or later — organizations behind on cumulative updates do not receive the lighter-weight automatic fix and must run EOMT manually.
- **Email-borne, user-interaction-dependent attack vector:** Because exploitation requires a user to open a crafted email in OWA, email filtering, user awareness, and OWA session-monitoring controls are relevant compensating controls that most organizations have not specifically tuned for this CVE's indicators.

## Residual Risk
Residual risk remains **High** even after applying EM Service or EOMT mitigation, because the mitigation is explicitly interim (does not fully close the vulnerability, has known coverage gaps for IE/Edge-IE-mode sessions) and no permanent patch timeline has been committed by Microsoft. Organizations should treat this as an open, actively-monitored risk rather than a closed finding until a permanent fix ships and is deployed.
