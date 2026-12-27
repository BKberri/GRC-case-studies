# Case Study: Optimizely Web Experimentation "OPTIMJACK" Script Compromise — Confirmed CISA KEV Addition (CVE-2026-132224)

**Category:** Cloud-Security
**Source:** CISA KEV (confirming an incident first logged register-only from vendor/press reporting on 2026-11-23)
**CVE ID:** CVE-2026-132224 — External Control of Critical State Data
**KEV Added:** 2026-11-24
**Risk Rating:** High
**Bundle Date:** 2026-11-30 (upgraded from register-only to full bundle following official KEV confirmation)

## Summary
A flaw in Optimizely's Web Experimentation (A/B testing) platform let an attacker serve malicious JavaScript — a payment-card skimmer, a crypto-wallet swapper, and an iOS exploit kit — through Optimizely-hosted scripts embedded on the visitor-facing pages of an estimated 178 organizations, including BBC, CNN, Zoom, and HSBC. This program first logged the incident register-only on 2026-11-16/23 from vendor and press reporting ("OPTIMJACK"). CISA has now added the underlying vulnerability, CVE-2026-132224 ("External Control of Critical State Data" in Optimizely Web Experimentation), to the Known Exploited Vulnerabilities catalog on 2026-11-24, confirming the root-cause CVE and triggering this program's upgrade from a register-only entry to a full case-study bundle.

## Why This Matters Beyond the CVE
This is a textbook fourth-party/third-party script supply-chain incident: the organizations whose sites served the malicious script did not write or deploy the malicious code themselves, and in most cases had no client-side control capable of detecting an unauthorized change to a script their own site had never directly authored, only embedded. For any organization running payment pages, login flows, or other sensitive visitor-facing pages, this incident is a direct argument for third-party script inventory and change-detection controls mandated or strongly implied by PCI-DSS v4.0 Requirements 6.4.3 and 11.6.1 — requirements many organizations treat as a checkbox rather than an operational monitoring program.

## Artifact Index
| File | Description |
|---|---|
| 01_Threat_Intelligence.md | Full technical threat intelligence report |
| 02_Risk_Assessment.md | Risk scoring and control gap analysis |
| 03_BIA.md | Business impact analysis |
| 04_Control_Mapping.md | Framework control mapping |
| 05_Executive_Summary.md | Board/CISO-level summary |
| 06_POAM_Remediation.md | Plan of Action & Milestones |

## Key Facts
- **CVE/Advisory ID:** CVE-2026-132224 (External Control of Critical State Data); register row RR-163 updated in place with this confirmed CVE ID — no new register row created per the duplicate-row-check rule, since this is the same underlying incident first logged 2026-11-16/23
- **KEV Added:** 2026-11-24 | **CISA Due Date:** per standard BOD 26-04 remediation window for the confirmed vulnerability class
- **Affected Technology:** Optimizely Web Experimentation (third-party script embedded on customer-operated websites)
- **Scope:** Approximately 178 organizations with Optimizely-hosted scripts serving malicious payloads, including BBC, CNN, Zoom, and HSBC
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, CIS Controls v8, PCI DSS v4.0
- **Exploitation Status:** Confirmed actively exploited; CISA KEV listing (2026-11-24) independently confirms exploitation evidence CISA requires for KEV inclusion

## Related Cases
Register row RR-163 (original register-only entry, 2026-11-16/23). No other third-party-script supply-chain case currently logged in this program; thematically related to this program's broader software-supply-chain finding category (cf. LiteLLM 1.107.0 compromise, 2026-10-21; Microsoft agent-framework PyPI credential-stealer and Cursor/Fireworks AI trojanized-extension incidents, both 2026-11-23).
