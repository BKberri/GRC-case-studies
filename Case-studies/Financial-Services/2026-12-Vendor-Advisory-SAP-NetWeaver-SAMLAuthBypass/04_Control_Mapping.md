# Control Mapping
## 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| GOVERN | GV.SC-06 | SAP/ERP patch-management SLAs should distinguish authentication-affecting fixes for emergency fast-tracking outside standard ERP change windows |
| IDENTIFY | ID.AM-02 | Asset inventories must flag SAML-enabled ICF services and their network reachability (internet vs. trusted-network-only) |
| PROTECT | PR.AA-03 | Standing SAP*/DDIC privileged accounts require hardening (disablement or strict controls) independent of this specific CVE |
| DETECT | DE.CM-03 | SAML POST/metadata-fetch patterns and SAP*/DDIC logon events require dedicated monitoring per Onapsis's published IOCs |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| IA-2 | Identification and Authentication | Core authentication mechanism (SAML assertion verification) failed to validate assertions against the identity provider |
| AC-6 | Least Privilege | Standing universal privileged accounts (SAP*/DDIC) represent a least-privilege violation independent of this CVE, compounding its impact |
| AU-6 | Audit Record Review, Analysis, and Reporting | Post-incident review must specifically search for the Onapsis-published IOC patterns across the patch-gap exposure window |
| CM-3 | Configuration Change Control | New-user and role-change audit trails are the primary detection mechanism for unauthorized post-exploitation activity |
| CP-2 | Contingency Planning | Financial-system compromise contingency planning should explicitly address SOX-controls-impact assessment, not only technical recovery |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.5 | Secure authentication — SAML assertion verification is a core secure-authentication control that failed in this case |
| A.5.18 | Access rights — standing universal privileged accounts should be reviewed and restricted as a standing control, not only in response to this CVE |
| A.8.16 | Monitoring activities — SAML endpoint and privileged-account logon monitoring per the published IOCs |

### CIS Controls v8
| Control | Safeguard | Finding / Remediation |
|---|---|---|
| Control 6 | 6.8 — Define and Maintain Role-Based Access Control | Review and restrict SAP*/DDIC account usage and any roles assigned during the patch-gap exposure window |
| Control 4 | 4.7 — Manage Default Accounts | SAP's standard default privileged accounts (SAP*/DDIC) require explicit default-account-management controls |
| Control 8 | 8.5 — Collect Detailed Audit Logs | SAML and privileged-logon audit logging detail must support the IOC patterns Onapsis published |
