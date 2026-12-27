# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-Azure-APIM-AuthBypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Check Azure Service Health portal to confirm whether any tenant APIM instances were flagged as impacted | Cloud Infrastructure / Azure Platform Team | Critical | 2026-12-07 | Open |
| 2 | Rotate all credentials and secrets managed or brokered through affected APIM instances | Cloud Security / Secrets Management | Critical | 2026-12-09 | Open |
| 3 | Investigate downstream backend systems reachable via affected credentials for unexpected activity | Security Engineering / SOC | Critical | 2026-12-11 | Open |
| 4 | Confirm APIM instances are on a currently supported tier and review migration path off Classic tier where applicable | Cloud Architecture | High | 2027-01-09 | Open |
| 5 | Add anomalous secrets-management API call detection to SIEM monitoring for API management control planes | Detection Engineering | High | 2026-12-21 | Open |

**Specific remediation:** Confirm impact status via Azure Service Health, rotate every credential or secret managed through an affected APIM instance, and review every downstream system those credentials could reach for signs of unauthorized access, per Microsoft's published guidance.
