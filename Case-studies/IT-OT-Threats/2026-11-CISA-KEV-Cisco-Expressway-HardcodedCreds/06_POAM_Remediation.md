# POA&M - Plan of Action & Milestones
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Upgrade all clustered Expressway-C/Expressway-E devices to X15.5.20 or later | Collaboration/UC Infrastructure Owner | Critical | 2026-11-27 | Open |
| 2 | For X14-and-earlier devices, plan and execute migration to a currently supported fixed release | Collaboration/UC Infrastructure Owner | Critical | 2026-12-05 | Open |
| 3 | Review Expressway device logs for anomalous command execution or session activity predating the patch | Security Engineering | High | 2026-11-27 | Open |
| 4 | Escalate to Cisco TAC to confirm affected status for releases X15.5.4-X15.5.19 | Collaboration/UC Infrastructure Owner | Medium | 2026-12-01 | Open |
| 5 | Review the companion Unified CM/voice-products hardening advisory for applicability to the same organization's UC stack | Collaboration/UC Infrastructure Owner | Medium | 2026-12-10 | Open |

**Specific remediation:** Upgrade every clustered Expressway device to X15.5.20 (or migrate off X14-and-earlier releases) per Cisco's advisory; no configuration-level workaround exists, so patching is the only control that closes this exposure.
