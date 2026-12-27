# Risk Assessment
## 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Cisco confirms active exploitation since November 2026; CISA KEV-listed 2026-12-16 with a 3-day federal remediation deadline, the shortest standard BOD 26-04 window, reserved for the most severe confirmed-exploited flaws |
| Impact | 5 — Full system compromise | Unauthenticated, no user interaction, root-level remote code execution on perimeter network security infrastructure — the highest possible impact tier |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Patch deferred as "routine hardening":** The defining control failure in this case is not a missing patch SLA — the fix existed since September 16 — but a patch-prioritization process that could not distinguish a root-RCE fix from routine maintenance because Cisco itself had not yet recognized or disclosed the flaw. Any organization whose patch cadence treats "hardening" releases as lower-priority than "security advisory" releases carries latent exposure to this exact failure mode again.
- **Perimeter VPN infrastructure as a single point of unauthenticated exposure:** Remote-access VPN web servers are internet-facing by design; an unauthenticated root-RCE in that component collapses the entire perimeter security boundary the firewall is meant to enforce.
- **No workaround exists:** Organizations that cannot patch within the federal deadline have no compensating control available other than disabling remote-access VPN entirely — a significant operational impact that elevates the urgency of patch scheduling above typical change-management cadence.
- **Companion authentication-bypass flaws in the same subsystem:** Four additional CVEs in the same VPN web-server component, disclosed the same day, indicate the subsystem as a whole warrants architectural review rather than single-CVE remediation.

## Residual Risk
Residual risk remains **High** until every in-scope ASA/FTD device is confirmed on a fixed release, because the silent-patch history means standard patch-compliance reporting (which typically tracks CVE-linked advisories) may not have flagged the September hardening release as having closed this gap — asset inventories should be validated against actual running build/version rather than against "patched CVE-2026-131524" status alone, since many devices may already be on the fixed build without that fact having been tracked as security-relevant until now.
