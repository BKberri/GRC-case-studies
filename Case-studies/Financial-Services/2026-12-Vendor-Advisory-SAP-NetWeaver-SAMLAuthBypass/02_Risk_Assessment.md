# Risk Assessment
## 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Onapsis confirms exploitation began the second week of December 2026, roughly one month after the November 10 patch — a classic patch-gap exploitation window |
| Impact | 5 — Full system compromise | Superuser-equivalent (SAP*/DDIC) authentication bypass with zero credentials against the ERP/finance platform of record; full access to financial, HR, and operational data and processes |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Patch-gap exploitation window:** A full month elapsed between patch availability (2026-11-10) and confirmed active exploitation (second week of December) — this is squarely within most organizations' standard SAP change-management and testing cycles, meaning the typical "test before production patch" cadence for ERP systems is itself a measurable risk window for a flaw of this severity. SAP patches affecting authentication should be fast-tracked outside standard ERP change windows.
- **Internet-reachable SAML endpoints:** Any organization with its SAML ACS or SAML-enabled ICF services reachable from the internet (rather than restricted to trusted networks or behind a reverse proxy with additional authentication) has materially higher exposure; SAP and Onapsis both recommend restricting SAML endpoint exposure regardless of patch status.
- **Standing privileged account exposure (SAP*/DDIC):** These accounts are universally present in SAP deployments by default, meaning the attacker does not need reconnaissance to identify a high-value target username — a standing control gap independent of this specific CVE that elevates the severity of any future SAP authentication-bypass finding.
- **Patching does not reverse prior unauthorized access:** Organizations that were exploited during the patch-gap window retain whatever changes (new users, role grants) an attacker made during that access; patch deployment alone does not detect or remediate this.

## Residual Risk
Residual risk remains **High** until a full investigation for Onapsis's published indicators of compromise (anomalous SAML POST bursts, SAP*/DDIC logons, unexplained new users or role changes) is completed on every internet-reachable or otherwise exposed NetWeaver AS ABAP system covering the full window from patch availability (2026-11-10) through confirmed-patched status — not merely confirmation that the patch is now applied.
