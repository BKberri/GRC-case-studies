# POA&M - Plan of Action & Milestones
## 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Confirm SAP Security Note #3849308 applied to every NetWeaver AS ABAP / ABAP Platform instance with SAML enabled | SAP Basis / ERP Platform Team | Critical | 2026-12-23 | Open |
| 2 | Restrict network reachability of SAML ACS / SAML-enabled ICF services to trusted networks only | Network Security | Critical | 2026-12-20 | Open |
| 3 | Investigate logs for Onapsis IOCs (SAML POST bursts, SAP*/DDIC logons, unexplained user/role changes) from 2026-11-10 forward | Security Engineering / SAP Basis | Critical | 2026-12-24 | Open |
| 4 | If unauthorized access is confirmed, initiate SOX-scoped incident response and notify internal audit / audit committee | GRC / Internal Audit | Critical | Immediate upon finding | Open |
| 5 | Review and restrict standing SAP*/DDIC account usage independent of this CVE | SAP Basis / Identity Team | High | 2027-01-15 | Open |
| 6 | Establish an emergency fast-track patch process for authentication-affecting SAP Security Notes, bypassing standard ERP testing cadence | GRC / SAP Platform Team | Medium | 2027-01-31 | Open |

**Specific remediation:** Apply SAP Security Note #3849308 to every affected NetWeaver instance via emergency change process; restrict SAML endpoint network exposure regardless of patch status; and conduct a full log review for Onapsis's published indicators of compromise across the full patch-gap window (2026-11-10 forward), escalating to SOX-scoped incident response if unauthorized SAP*/DDIC access or unexplained account/role changes are found.
