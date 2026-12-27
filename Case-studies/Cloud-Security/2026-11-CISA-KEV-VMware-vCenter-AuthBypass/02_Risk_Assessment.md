# Risk Assessment
## 2026-11-CISA-KEV-VMware-vCenter-AuthBypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-11-20; attributed campaign activity by ARMORY CASTLE/UNC5221 |
| Impact | 5 — Full system compromise/data breach | Authentication bypass on the single administrative control plane for an entire virtualization estate |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Authentication architecture:** Failed — the alternate-path/channel bypass defeats vCenter's authentication layer entirely for a remote, unauthenticated attacker.
- **Network exposure of management plane:** At risk — any vCenter instance reachable from a broader network segment (rather than isolated to a dedicated management network) is exposed to this vector; organizations should treat vCenter management-interface exposure as a standing control gap independent of this specific CVE.
- **Patch cadence for virtualization control-plane software:** vCenter patching is frequently deprioritized relative to guest-OS patching because of maintenance-window and downtime sensitivity; this CVE's zero-workaround status removes the option to defer via compensating controls.
- **Threat intelligence on actor-specific TTPs:** Organizations with no visibility into ARMORY CASTLE/UNC5221 TTPs (having not been a BeyondTrust-case target) may lack detection content tuned to this actor's post-compromise behavior.

## Residual Risk
Residual risk remains **Critical** until patched — there is no vendor-sanctioned workaround, and the authentication bypass is a complete control failure rather than a partial one. Post-patch residual risk drops to Medium pending confirmation that no pre-patch compromise occurred (vCenter audit logs and vpxd/vami logs should be reviewed for anomalous authentication events prior to applying the fix).
