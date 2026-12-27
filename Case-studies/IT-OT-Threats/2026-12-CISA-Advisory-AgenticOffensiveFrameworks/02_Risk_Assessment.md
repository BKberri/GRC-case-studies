# Risk Assessment
## 2026-12-CISA-Advisory-AgenticOffensiveFrameworks

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA confirms "numerous" active incidents across FCEB, SLTT, and critical infrastructure targets as of November 2026; independently corroborated by Microsoft's dated report of a live ISP incident |
| Impact | 5 — Full system compromise/data breach | Demonstrated capability to achieve web-shell-level compromise of internet-facing servers within ~13 minutes of initial engagement; targets span federal agencies and critical infrastructure |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Patch and exposure-window assumptions:** Existing vulnerability-management SLAs (days to weeks) were built around human-paced exploitation timelines; AOF-enabled intrusion-to-impact in minutes invalidates any assumption that a published CVE has a practical grace period before exploitation.
- **Detection tuned to human operator cadence:** SIEM/SOAR alerting thresholds built around "unusual but plausibly human" activity volumes will under-detect AOF-driven bursts of automated reconnaissance, exploitation, and exfiltration occurring at machine speed.
- **Least-privilege for service principals and public-facing appliances:** The advisory specifically calls out giving public-facing appliances and service principals access only to the resources they need — a standing IAM hygiene gap this program has repeatedly logged (cf. Storm-3168, GPUStack, Strands Agents Tools cases) that AOFs now weaponize faster.
- **Incident response playbooks not scoped to AOF-speed incidents:** Standard IR runbooks assume analyst-paced triage; the advisory explicitly calls for pre-authorized, pre-tested containment actions so responders are not the bottleneck during a machine-speed incident.

## Residual Risk
Residual risk remains **Critical** for any organization that has not already (a) hardened public-facing assets and service-principal/API permissions to least privilege, (b) centralized logging to a tamper-resistant SIEM with detection content for high-volume automated-activity bursts, and (c) pre-authorized rapid containment actions in its incident response plan. Organizations with all three controls mature can reasonably target Medium-High residual risk; AOFs do not introduce new vulnerabilities, so an organization with disciplined patch management, MFA, segmentation, and tested IR already addresses the majority of the underlying exposure — the increase in risk is concentrated in detection and response speed, not in net-new attack surface.
