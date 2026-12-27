# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-PingIDM-PrivEsc-Chain

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all PingIDM instances and confirm version (7.0.0–8.1.1 affected) | IAM Platform Team | Critical | 2026-12-08 | Open |
| 2 | Upgrade all affected PingIDM instances to 8.1.2, 8.0.3, or 7.5.4 | IAM Platform Team | Critical | 2026-12-10 | Open |
| 3 | Apply the vendor-required configuration update on upgraded instances — do not treat upgrade alone as complete remediation | IAM Platform Team | Critical | 2026-12-10 | Open |
| 4 | Review PingIDM audit logs for managed-object-copying and policy-object-validation activity indicating possible pre-patch exploitation | Security Engineering / IAM | Critical | 2026-12-14 | Open |
| 5 | Review access and identity records provisioned through PingIDM during the exposure window for unauthorized changes | IAM / Identity Governance | High | 2026-12-18 | Open |
| 6 | Add detection content for anomalous managed-object and policy-validation API activity to SIEM monitoring of IAM platforms | Detection Engineering | Medium | 2027-01-09 | Open |

**Specific remediation:** Upgrade every PingIDM instance to 8.1.2, 8.0.3, or 7.5.4 and confirm the vendor's required configuration update is applied; treat any instance that cannot be confirmed fully remediated within 72 hours as a candidate for precautionary credential rotation across the applications it governs.
