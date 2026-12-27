# POA&M — Plan of Action & Milestones
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Upgrade all GPUStack deployments to version 2.2.0 or later | AI/MLOps Infrastructure Owner | Critical | 2026-11-18 | Open |
| 2 | Audit all administrative API keys on affected clusters; revoke any not traceable to a known change record | Security Engineering | Critical | 2026-11-19 | Open |
| 3 | Rotate all cloud credentials (IAM roles/keys) reachable by the GPUStack cluster-manager process | Cloud Security | Critical | 2026-11-20 | Open |
| 4 | Remove reliance on client-supplied headers (`X-GPUStack-Real-IP`) for trust/authentication decisions; re-architect reverse-proxy trust configuration | Platform Engineering | High | 2026-11-30 | Open |
| 5 | Add detection rule for anomalous administrative API key creation on self-hosted AI infrastructure | Detection Engineering / SOC | High | 2026-12-05 | Open |
| 6 | Extend the AI-system risk register / inventory to explicitly capture self-hosted GPU/inference cluster managers as in-scope AI infrastructure assets | AI Governance / GRC | Medium | 2026-12-15 | Open |

**Specific remediation:** Upgrade to GPUStack 2.2.0+, scope cloud IAM credentials to least privilege for the cluster-manager service account specifically, and audit/revoke any administrative API keys created outside normal change management — generic "patch promptly" guidance is insufficient given the documented persistence and credential-theft outcome.
