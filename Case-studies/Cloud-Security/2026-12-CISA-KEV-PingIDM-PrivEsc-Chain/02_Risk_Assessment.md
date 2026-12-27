# Risk Assessment
## 2026-12-CISA-KEV-PingIDM-PrivEsc-Chain

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Both CVE-2026-80325 and CVE-2026-80326 are CISA KEV-listed as of 2026-12-04 |
| Impact | 5 — Full system compromise/data breach | Chained exploitation yields arbitrary code execution on the identity-management server itself, the system of record for access decisions across every application it governs |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Field-level access control enforcement:** CVE-2026-80326 shows that object-copying operations were not re-evaluated against field-level permissions, a pattern worth auditing in any internally built workflows that copy or clone managed objects.
- **Policy-object validation as an execution surface:** CVE-2026-80325 demonstrates that a policy-validation feature — not an obviously "dangerous" function — was usable to execute arbitrary scripts; organizations should treat policy/workflow configuration features in IAM platforms as a security-sensitive surface requiring the same scrutiny as authentication logic itself.
- **Upgrade-without-configuration-change gap:** Vendor guidance explicitly notes that upgrading to the fixed-by-default versions (8.1.2, 8.0.3, 7.5.4) for new installs still requires a configuration update on existing deployments — a nuance that increases the risk of organizations believing they are remediated after an upgrade when they are not.
- **Standing-privilege exposure in IAM platforms:** Because PingIDM is the IAM system of record, any compromise here has multiplicative downstream impact across every application and identity it governs — a materially higher consequence than an equivalent flaw in a single downstream application.

## Residual Risk
Residual risk remains **Critical** until both CVEs are remediated and the required configuration update is confirmed applied (not just the version upgrade). Given the Scope-Changed nature of CVE-2026-80325 (CVSS 3.1 vector S:C) and the IAM-platform blast radius, this program recommends treating any PingIDM instance that cannot be immediately confirmed remediated as a candidate for emergency credential rotation across downstream applications it governs, pending confirmation that no exploitation occurred.
