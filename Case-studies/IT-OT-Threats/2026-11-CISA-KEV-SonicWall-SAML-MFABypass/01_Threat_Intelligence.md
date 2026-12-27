# Threat Intelligence Report
## 2026-11-CISA-KEV-SonicWall-SAML-MFABypass
**Date:** 2026-11-16 | **Source:** SonicWall PSIRT advisory; CISA KEV (added 2026-11-06) | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
SonicWall SonicOS SSL-VPN is a remote-access gateway widely deployed across small and mid-sized enterprises. CVE-2026-19868 is a flaw in the SAML-based multi-factor authentication enforcement logic that allows an attacker to bypass MFA on the SSL-VPN login path entirely. SonicWall confirmed active exploitation in the wild and shipped a fix; CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-11-06.

## Program Gap Disclosure
This finding's KEV-addition date (2026-11-06) falls inside the report window this program closed out as version v19 (2026-11-02 through 2026-11-09), but it was not captured in that run. It is logged this run dated to its actual KEV-addition date rather than silently dropped or backdated without disclosure, consistent with this program's established no-silent-drop practice applied to prior gaps (TeamCity/v13, Storm-3168/v14, NIST-NSA-CISA agentic-AI guidance/v17). Recommend a periodic look-back audit of KEV additions against this program's logged entries to catch gaps closer to real time.

## Technical Details

### Primary Finding — CVE-2026-19868 (KEV, actively exploited)
- **CVSS Score:** Not confirmed to a specific numeric value in secondary reporting reviewed; confirm against SonicWall's own PSIRT advisory and NVD at remediation time.
- **Affected Vendor/Product/Version:** SonicWall SonicOS, SSL-VPN component with SAML-enforced MFA configured. Exact affected version range should be confirmed against SonicWall's own advisory before patch verification.
- **Vulnerability Type:** Authentication bypass — specifically defeats SAML-based MFA enforcement on the SSL-VPN login flow, rather than a generic unauthenticated-access flaw.
- **Exploitation Status:** Actively exploited in the wild; confirmed by both SonicWall and CISA KEV.
- **Threat Actor Attribution:** Not publicly named in reporting reviewed as of this sweep.
- **MITRE ATT&CK Technique IDs:** T1556 (Modify Authentication Process), T1078 (Valid Accounts — effectively obtained once MFA is bypassed), T1133 (External Remote Services)
- **CISA Remediation Due Date:** Confirm against the live CISA KEV catalog entry; not independently confirmed to an exact date in secondary reporting reviewed for this report.

## Affected Technology Context
SSL-VPN gateways remain one of the most consistently targeted perimeter technologies tracked by this program (Ivanti, Check Point, Citrix NetScaler, and now SonicWall all appear in this register across 2026). What distinguishes an MFA-bypass finding from a generic authentication-bypass finding is that it specifically defeats the compensating control organizations rely on when password hygiene fails — meaning organizations that believe they are protected because MFA is "on" may not be, until this specific class of vendor-implementation flaw is patched.

## Intelligence Source Links
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- BleepingComputer: https://bleepingcomputer.com/news/security/sonicwall-warns-of-new-ssl-vpn-mfa-bypass-flaw-exploited-in-attacks
- eSecurityPlanet: https://www.esecurityplanet.com/vulnerabilities/news-sonicwall-sslvpn-authentication-bypass-cve-2026-19868/
- SecurityWeek: https://securityweek.com/sonicwall-patches-exploited-sonicos-bug-that-weakens-vpn-logins
