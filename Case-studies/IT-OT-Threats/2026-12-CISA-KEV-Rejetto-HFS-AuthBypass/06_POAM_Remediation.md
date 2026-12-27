# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all Rejetto HFS instances (3.0.0–3.2.0) across the environment | IT Asset Management | Critical | 2026-12-08 | Open |
| 2 | Upgrade all HFS instances to version 3.2.1 or later, prioritizing internet-exposed systems | Infrastructure / System Owners | Critical | 2026-12-10 | Open |
| 3 | Restrict internet exposure of any HFS instance that cannot be immediately patched | Network Security | Critical | 2026-12-08 | Open |
| 4 | Conduct forensic triage per BOD 26-04 guidance on all internet-exposed instances to rule out prior compromise | Security Engineering / Incident Response | Critical | 2026-12-15 | Open |
| 5 | Review outbound traffic logs from HFS hosts for relay/pivot indicators consistent with the GT13 campaign | Threat Intelligence / SOC | High | 2026-12-15 | Open |
| 6 | Add HFS and similar self-hosted file-sharing tools to the SBOM/dependency security review cadence | GRC / Application Security | Medium | 2027-01-15 | Open |

**Specific remediation:** Apply HFS 3.2.1 to every instance; for any instance that cannot be patched within 72 hours, remove internet exposure as an interim compensating control and document the exception per standard risk-acceptance process.
