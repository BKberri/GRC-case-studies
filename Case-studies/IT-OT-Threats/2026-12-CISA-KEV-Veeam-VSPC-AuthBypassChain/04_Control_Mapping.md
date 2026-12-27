# Control Mapping
## 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.AM-02 | Asset inventory must explicitly include MSP-managed VSPC instances, not only directly-operated infrastructure |
| PROTECT | PR.PS-04 | Backup-management-plane patching requires SLA parity with production-system patching, not a lower-priority tier |
| PROTECT | PR.AA-05 | Agent-authentication mechanisms require hardening against impersonation independent of this specific CVE |
| DETECT | DE.CM-01 | Management-server file-write activity and agent-authentication events require monitoring for the documented exploitation pattern |
| RECOVER | RC.RP-01 | Backup integrity must be validated before reliance, given confirmed targeting of this specific backup-management platform |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-10 | Information Input Validation | Path-traversal flaw indicates insufficient input validation on file-path handling in the management server |
| IA-2 | Identification and Authentication | Agent-impersonation flaw indicates insufficient mutual authentication between VSPC and managed agents |
| CP-9 | System Backup | Backup-infrastructure integrity must be independently verifiable, not solely dependent on the management console's own reporting |
| CM-6 | Configuration Settings | Confirm every managed instance's configuration reflects the KB4893-or-later patch level |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.9 | Configuration management — patch-level configuration must be independently verified across all VSPC instances, including MSP-managed ones |
| A.5.17 | Authentication information — agent-credential handling requires review given the demonstrated impersonation path |
| A.8.13 | Information backup — backup integrity verification is a required control given confirmed targeting of backup-management infrastructure |

### CIS Controls v8
| Control | Safeguard | Finding / Remediation |
|---|---|---|
| Control 7 | 7.4 — Perform Automated Application Patch Management | Confirm KB4893-or-later on every VSPC instance by the 2026-12-19 federal deadline |
| Control 11 | 11.2 — Perform Automated Backup | Validate backup integrity independent of VSPC's own management console given confirmed platform compromise risk |
| Control 13 | 13.1 — Centralize Security Event Alerting | Centralize VSPC management-server and agent-authentication event logging for exploitation-pattern detection |
