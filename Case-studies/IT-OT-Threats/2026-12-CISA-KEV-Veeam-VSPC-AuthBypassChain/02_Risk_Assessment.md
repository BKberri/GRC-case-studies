# Risk Assessment
## 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Independently confirmed by the Canadian Centre for Cyber Security ahead of KEV listing; CISA KEV-confirmed 2026-12-16 with a 3-day federal deadline |
| Impact | 5 — Full system compromise | Management-plane compromise of backup infrastructure with multi-tenant blast radius (agent-impersonation credential theft reaches every managed tenant); classic ransomware-precursor pattern — compromise the backups to block recovery before deploying ransomware |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Four-month patch gap already elapsed:** The patch has been available since August 2026; any instance still vulnerable as of this KEV confirmation has had a four-month remediation window, indicating either asset-inventory gaps (unknown/unmanaged VSPC instances) or deprioritization of backup-management-plane patching relative to production-system patching.
- **Multi-tenant blast radius inherent to the platform's design:** VSPC's entire purpose is centralized management of backup agents across many tenants — the same design that makes it operationally valuable makes a management-plane compromise uniquely high-impact, since a single compromised VSPC instance can expose every tenant it manages.
- **Backup infrastructure as a ransomware-actor priority target:** Confirmed exploitation by ransomware-affiliated actors (per CCCS) fits an established pattern in which attackers specifically target backup/recovery infrastructure before deploying ransomware, to eliminate the victim's recovery option and increase ransom-payment pressure.
- **Fix-build confirmation gap:** Secondary reporting on VSPC 9.4 (reportedly GA 2026-12-15) could not confirm whether this release specifically remediates CVE-2026-58072/58073 beyond the original August KB4893 fix — organizations should verify directly against Veeam's own advisory rather than assuming the newest version is sufated.

## Residual Risk
Residual risk remains **High** for any organization that has not independently confirmed every VSPC instance (including any MSP-managed instance a third party operates on the organization's behalf) is running a build that includes KB4893 or later. Given the confirmed ransomware-actor interest in this specific platform, any instance confirmed vulnerable should be treated as a potential active-compromise case pending forensic review, not merely a patch-gap finding.
