# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all VSPC instances, including MSP-managed ones; confirm KB4893-or-later patch level | Backup/Infrastructure Team | Critical | 2026-12-18 | Open |
| 2 | Obtain written patch-status confirmation from any MSP managing VSPC on the organization's behalf | Vendor Management / GRC | Critical | 2026-12-19 | Open |
| 3 | Review management-server and agent-authentication logs for path-traversal/impersonation indicators since August 2026 | Security Engineering / SOC | Critical | 2026-12-22 | Open |
| 4 | Validate recent backup integrity against known-good checksums/snapshots given confirmed platform-targeting | Backup/Infrastructure Team | High | 2026-12-23 | Open |
| 5 | Reassess backup-infrastructure patch SLAs to close the ~4-month gap between August patch availability and this KEV confirmation | GRC / Vulnerability Management | Medium | 2027-01-31 | Open |

**Specific remediation:** Confirm every Veeam Service Provider Console instance — including any operated by a third-party MSP — is running KB4893 or later by the 2026-12-19 federal deadline; obtain written confirmation from any managing MSP rather than assuming coverage; and validate backup data integrity given confirmed ransomware-actor targeting of this specific platform.
