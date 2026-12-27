# 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass
**Date:** 2026-11-30 | **Source:** CISA KEV (added 2026-11-30); VulnCheck disclosure | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Rejetto HTTP File Server (HFS), a free, open-source self-hosted file-sharing server used on Windows, Linux, and macOS, contains a critical use-of-cryptographically-weak-PRNG vulnerability (CVE-2026-61500, CVSS 9.8/9.3). Versions 3.0.0 through 3.2.0 derive the session-cookie signing key from the non-cryptographic `Math.random()` generator and disclose outputs of that same generator to unauthenticated clients during login. A remote, unauthenticated attacker can collect a small number of login responses, reconstruct the generator's internal state, recover the signing key, forge a valid administrator session cookie, and achieve remote code execution via HFS's `server_code` configuration feature. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-11-30 with a forensic-triage requirement under BOD 26-04 and an FCEB remediation deadline of 2026-12-03. Separately, threat-intelligence firm GreyNoise attributed a threat cluster it tracks as GT13 to using compromised HFS servers as operational relay infrastructure in a campaign that compromised 22 organizations' Check Point security management servers between 2026-10-17 and 2026-11-02 — meaning this flaw is already a confirmed pivot point into further infrastructure compromise, not merely a standalone file-server risk.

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
- **CVE/Advisory ID:** CVE-2026-61500 (CISA KEV, added 2026-11-30)
- **CVSS Score:** 9.8 (CVSS 3.1) / 9.3 (CVSS 4.0) — Critical
- **Affected Technology:** Rejetto HTTP File Server (HFS) versions 3.0.0–3.2.0; fixed in 3.2.1
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited in the wild; CISA KEV-listed 2026-11-30; forensic triage required under BOD 26-04
- **CISA Remediation Due Date:** 2026-12-03 (FCEB agencies, per BOD 26-04)
- **Exposure:** Shadowserver tracks over 900 internet-exposed HFS instances, concentrated in China (205) and the United States (121)
- **Vendor fix:** HFS 3.2.1 (GitHub release)

## Related Cases
GreyNoise's attribution of the GT13 threat cluster using compromised HFS servers as relay infrastructure to reach 22 organizations' Check Point management servers (2026-10-17 to 2026-11-02) places this finding in the same "edge infrastructure as a pivot point" category this program has tracked across prior findings (Cisco ISE, Citrix NetScaler, BeyondTrust Remote Support, VMware vCenter): attackers are consistently using compromised management-plane or file-sharing infrastructure as a relay or staging point for further intrusions, not as a terminal objective.
