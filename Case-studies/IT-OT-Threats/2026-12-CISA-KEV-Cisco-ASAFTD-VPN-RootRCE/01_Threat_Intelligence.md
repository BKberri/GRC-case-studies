# Threat Intelligence Report
## 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE
**Date:** 2026-12-16 | **Source:** Cisco PSIRT; CISA KEV; BleepingComputer | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-131524 is a maximum-severity (CVSS 10.0) unauthenticated remote code execution vulnerability in the VPN web server of Cisco Secure Firewall ASA and FTD software. An attacker with network access to a device running remote-access SSL VPN or IKEv2 VPN with client services can send crafted HTTP requests to the VPN web server and either execute arbitrary code as root or crash the device — no credentials or user interaction required. Cisco's own PSIRT disclosure timeline is the most notable fact of this case: the fix shipped silently inside a routine September 16, 2026 "hardening" release with no CVE assigned and no advisory published. Cisco PSIRT only learned of active in-the-wild exploitation in November 2026, via its own TAC (Technical Assistance Center) support-case investigations — meaning attackers found and weaponized this flaw before Cisco itself recognized it as a distinct, disclosable vulnerability. The CVE was formally assigned and the advisory published on 2026-12-16, three months after the silent fix, and CISA added it to the Known Exploited Vulnerabilities catalog the same day with a federal remediation deadline of 2026-12-19.

## Technical Details

### Primary Finding — CVE-2026-131524 (KEV, actively exploited, patched September 2026)
- **CVSS Score:** 10.0 (Critical) — no higher score exists on the scale
- **Vulnerability Type:** Improper buffer handling in the VPN web server (heap-related memory-safety defect per independent researcher reporting; Cisco's own advisory text does not specify the CWE)
- **Affected Vendor/Product:** Cisco Secure Firewall ASA (133 affected releases, earliest ASA 9.16.1) and FTD (60 affected releases, earliest FTD 7.0.0) — only when remote-access SSL VPN (`webvpn`) or IKEv2 remote-access VPN with client services is enabled on at least one interface. Cisco Secure Firewall Management Center is confirmed **not** affected.
- **Exploitation Method:** An unauthenticated remote attacker sends specially crafted HTTP requests directly to the VPN web server component. Successful exploitation yields either a denial-of-service (device reload) or full remote code execution as root — the highest privilege level on the device.
- **Discovery Path:** Not through coordinated disclosure or bug bounty — Cisco PSIRT identified the active-exploitation pattern while investigating customer TAC support cases in November 2026, and traced it back to a flaw already silently closed by the September 16 hardening release.
- **Exploitation Status:** Actively exploited in the wild, confirmed by Cisco since November 2026; CISA KEV-listed 2026-12-16.
- **CISA Remediation Due Date:** 2026-12-19 (FCEB agencies).

### Patch Status
Fixed. The fix shipped inside Cisco's September 16, 2026 grouped hardening release — **before** the CVE existed and before most customers would have had any signal that the update addressed an exploitable root-RCE condition rather than routine hardening. Organizations that deferred this release as "non-critical hardening" are now confirmed to be running vulnerable code against a flaw under active, root-level exploitation. Current fixed releases: ASA 9.20.4.54, ASA 9.22.3.50, ASA 9.24.10.3 (9.18 and 9.23 require migration to a fixed train); FTD 7.4 via hotfix 7.4.12-HZ-3 or 7.4.13 (Jan 2027), FTD 7.6 via hotfix 7.6.10-ES-1 or 7.6.11 (Jan 2027), and FTD 10.1 via platform-specific hotfixes (7.2 and earlier, and 7.7/10.0, require migration).

### Related Same-Day Disclosure
Cisco published a companion advisory the same day (cisco-sa-asaftd-authbypass-h79qD82x, four additional CVEs: CVE-2026-131525/131526/131527/131529, CVSS 5.3–7.4) covering separate SSL VPN authentication-bypass, session-hijack, and login-cancellation DoS flaws in the same VPN subsystem. Cisco states these are **not** confirmed exploited and are independent of CVE-2026-131524, but the concentration of VPN web-server flaws disclosed together increases the urgency of a full subsystem review rather than single-CVE patching.

### No Workaround
Cisco states no workaround exists for CVE-2026-131524. Patching (or migrating to a fixed release train) is the only remediation path; disabling remote-access VPN entirely is the only interim compensating control for organizations that cannot patch immediately.

## Intelligence Source Links
- BleepingComputer: https://bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks
- Cisco Security Advisory (SSL VPN companion bypass flaws): https://www.cisco.com/c/en/us/support/docs/csa/cisco-sa-asaftd-authbypass-h79qD82x.html
- Daily Security Review: https://dailysecurityreview.com/resources/cisco-asa-ftd-flaw-cve-2026-131524-exploited-fix-dates-to-september/
- CryptoBriefing: https://cryptobriefing.com/cisco-asa-ftd-vpn-flaw-exploited/
- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
