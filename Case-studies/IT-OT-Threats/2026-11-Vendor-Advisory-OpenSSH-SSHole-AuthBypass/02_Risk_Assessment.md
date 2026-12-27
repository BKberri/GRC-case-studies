# Risk Assessment
## 2026-11-Vendor-Advisory-OpenSSH-SSHole-AuthBypass

## Risk Scoring
| Method | Score | Rating |
|---|---|---|
| Likelihood x Impact Matrix | 5 x 4 = 20 | Critical |
| Time-to-Exploitation Factor | ~9 hours disclosure-to-mass-exploitation | Critical escalation factor |
| FAIR Qualitative | High loss exposure given SSH's role as the default remote-administration protocol across Linux infrastructure and containers | Critical |

## Risk Narrative
Likelihood is scored at 5 given the confirmed mass automated scanning and exploitation observed within approximately nine hours of disclosure - one of the fastest weaponization timelines this program has tracked, leaving organizations an extremely narrow patch window. Impact is scored at 4 rather than 5 because the vulnerability's practical reach depends on specific configuration conditions rather than affecting every OpenSSH deployment universally; however, because those conditions are disproportionately present in widely-used minimal container base images (Alpine Linux specifically), the effective population of vulnerable, internet-reachable hosts is still very large. The combination of near-immediate weaponization and SSH's role as the default remote-access protocol for Linux infrastructure justifies the Critical rating.

## Framework Control Gaps
- **NIST 800-53 IA-2 (Identification and Authentication):** Direct root cause - the authentication flow itself can be bypassed under the affected configuration.
- **CIS Control 4 (Secure Configuration):** Organizations building container images on Alpine or similar minimal bases without a patch-verification step in their build pipeline have a standing configuration-management gap this finding exposes.
- **NIST 800-53 SI-2 (Flaw Remediation):** The approximately nine-hour exploitation window demonstrates that standard patch-cycle timelines are insufficient for authentication-bypass findings on internet-facing SSH; organizations need an emergency-patch SLA for this vulnerability class.

## Residual Risk Statement
Residual risk drops to Low once all affected OpenSSH instances are patched or reconfigured out of the vulnerable condition and container build pipelines are updated to pin patched versions. Given the nine-hour exploitation window already observed, organizations that have not yet confirmed and remediated their exposure should treat residual risk as High and prioritize log review for the post-disclosure period over assuming no compromise occurred.
