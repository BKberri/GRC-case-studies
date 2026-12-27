# 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE
**Date:** 2026-12-16 | **Source:** Cisco PSIRT; CISA KEV (added 2026-12-16) | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Cisco Secure Firewall ASA and FTD software contain a maximum-severity (CVSS 10.0) unauthenticated remote code execution vulnerability (CVE-2026-131524) in the VPN web server, allowing an attacker with no credentials to execute code as root or crash the device via crafted HTTP requests. No workaround exists. The disclosure timeline is the defining fact of this case: Cisco silently fixed the flaw in a routine September 16, 2026 "hardening" release with no CVE or advisory, only discovered active in-the-wild exploitation in November 2026 through its own TAC support-case investigations, and did not publish the CVE and advisory until 2026-12-16 — three months after the fix shipped. CISA added the CVE to its Known Exploited Vulnerabilities catalog the same day, with a 3-day federal remediation deadline (2026-12-19), CISA's most aggressive standard window.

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
- **CVE/Advisory ID:** CVE-2026-131524 (CISA KEV, added 2026-12-16)
- **CVSS Score:** 10.0 — Critical (maximum possible score)
- **Affected Technology:** Cisco Secure Firewall ASA (133 affected releases, earliest 9.16.1) and FTD (60 affected releases, earliest 7.0.0) with remote-access SSL VPN or IKEv2 VPN with client services enabled; Secure Firewall Management Center not affected
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited since November 2026 per Cisco PSIRT; CISA KEV-listed 2026-12-16
- **CISA Remediation Due Date:** 2026-12-19 (FCEB agencies) — 3-day window
- **Patch Status:** Fixed since 2026-09-16 (silent hardening release); formal advisory and fixed-release matrix published 2026-12-16

## Related Cases
This is this program's fourth logged instance of a VPN/remote-access appliance root-level or authentication-bypass finding in 2026 (cf. RR-001/RR-002 Ivanti Connect Secure/Policy Secure; 2026-09-CISA-KEV-SonicWall-SMA1000-SSRFChain; 2026-10-CISA-KEV-BeyondTrust-RemoteSupport-AuthBypass), reinforcing perimeter remote-access infrastructure as a standing high-priority watch category. The silent-patch-then-late-disclosure pattern also echoes this program's October finding on Cisco Catalyst SD-WAN Manager (2026-10-CISA-KEV-Cisco-SDWAN-HexEncodingBypass), where exploitation likewise preceded formal disclosure via an active TAC case — now a recurring Cisco PSIRT discovery pattern worth tracking across future findings.
