# Control Mapping
## 2026-12-CISA-KEV-PingIDM-PrivEsc-Chain

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Field-level access controls and policy-object validation both failed to enforce intended permission boundaries |
| PROTECT | PR.PS-04 | Patch management for IAM-platform software should be treated as Tier-0 priority given governance blast radius |
| DETECT | DE.CM-01 | Audit logging for managed-object operations and policy-object validation activity should be monitored as a high-value detection surface |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| AC-3 | Access Enforcement | Field-level access controls were bypassable through managed-object copying operations |
| AC-6 | Least Privilege | Lower-privileged users could escalate to elevated or administrative-equivalent control |
| SI-2 | Flaw Remediation | Vendor-fixed versions available; upgrade must be paired with the required configuration update to be effective |
| IA-2 | Identification and Authentication | Compromise of the IAM system of record has downstream authentication-integrity implications for every governed application |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.5.15 | Access control — field-level and policy-based access controls both failed in this platform |
| A.5.18 | Access rights — identity-platform compromise risks unauthorized modification of access rights for every downstream application |
| A.8.9 | Configuration management — the vendor's upgrade-plus-configuration-update requirement should be tracked explicitly in change records |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 5 | Account Management | Identity-platform compromise directly threatens the integrity of account management across the environment |
| Control 6 | Access Control Management | Both CVEs represent access-control enforcement failures within the IAM platform itself |
| Control 7 | Continuous Vulnerability Management | KEV-listed critical CVEs require expedited remediation within the CISA-mandated window |
