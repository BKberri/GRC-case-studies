# Threat Intelligence Report
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE
**Date:** 2026-12-16 | **Source:** Microsoft MSRC; Offensive Security; CISA KEV; thehackernews | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-145705, dubbed "IIS2Bleed" by researchers, is an out-of-bounds read (CWE-125) in the Windows HTTP.sys driver's multipart range-response handling for HTTP/2 and HTTP/3 requests. When a requested byte range cannot be satisfied, HTTP.sys recalculates the range list but can still use the original range count when building the response, causing it to construct an extra response part and read past the end of the file buffer — leaking adjacent memory, including IIS web.config contents and ASP.NET machine keys. Microsoft rated the flaw "Important"/CVSS 7.5 and initially assessed exploitation as "Less Likely." That assessment did not hold: a public proof-of-concept for web.config disclosure and machine-key retrieval appeared within two days of patch release, and within a day after that, researchers published a full chain claiming remote code execution via ASP.NET ViewState deserialization using the stolen machine keys. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-12-16 as part of a 22-CVE batch, confirming active exploitation in the wild, with an 18-of-22 federal remediation deadline of 2026-12-19.

## Technical Details

### Primary Finding — CVE-2026-145705 "IIS2Bleed" (KEV, actively exploited, patched 2026-12-08)
- **CVSS Score:** 7.5 (Microsoft, information disclosure) — independent researcher Equixly scored the full exploitable attack chain 9.8, reflecting the gap between the vendor's narrow CVE-level score and the real-world chained impact
- **Vulnerability Type:** Out-of-bounds read (CWE-125) in HTTP.sys's HTTP/2 and HTTP/3 multipart range-response path; HTTP/1.1 uses a separate, unaffected code path
- **Affected Vendor/Product:** Windows 10 (1809, 21H2, 22H2), Windows 11 (24H2, 25H2, 26H1, 26H2), Windows Server (2019, 2022, 2025, including Server Core) running IIS. Windows Server 2016 and Windows 11 23H2 were not confirmed either way by Microsoft. Siemens advisory SSA-774070 also lists affected Siemens products built on the same Windows IIS stack — an IT/OT convergence point for any Siemens industrial software hosted on affected Windows builds.
- **Exploitation Chain:** (1) Attacker sends a crafted HTTP/2 or HTTP/3 multipart range request against an IIS server; the HTTP.sys out-of-bounds read discloses adjacent memory, including the web.config file and ASP.NET machine keys. (2) With the stolen machine keys, the attacker forges a valid ASP.NET ViewState payload. (3) IIS deserializes the attacker-controlled ViewState, achieving remote code execution. Step 1 is independently confirmed exploited; step 3 (full RCE) relies on unverified researcher-published repositories as of this report.
- **Exploitation Status:** CISA KEV-listed 2026-12-16 confirms active in-the-wild exploitation of at least the disclosure stage; Microsoft's original "Exploitation Less Likely" assessment is superseded by the KEV listing.
- **CISA Remediation Due Date:** 2026-12-19 (part of the 18-CVE group within the 22-CVE Dec-16 KEV batch).

### Patch Status
Fixed. Microsoft released patches on 2026-12-08 (December Patch Tuesday), with KB numbers varying by release — for example KB5134640 (Server 2019 / Windows 10 1809), KB5133464 (Server 2022), KB5134642 (Windows 10 21H2/22H2). Organizations must verify the exact KB for their edition/architecture against Microsoft's advisory.

### Remediation Beyond Patching
Because stolen machine keys remain valid even after patching, patch deployment alone does not revoke access an attacker may have already obtained:
- Disable HTTP/2 and HTTP/3 in HTTP.sys as an interim workaround where patching is delayed (note: this can disrupt gRPC and other HTTP/2-dependent services).
- Block `~` (tilde) URL patterns or remove the web.config 8.3 short-name alias to close the specific web.config-disclosure route (does not fix the underlying HTTP.sys flaw).
- **Rotate ASP.NET machine keys and any credentials stored in web.config on any server exposed prior to patching** — the single most important remediation step, since patching does not invalidate previously-disclosed keys.
- Verify remediation with the Microsoft-published detection guidance referenced in vendor advisories.

## Intelligence Source Links
- Offensive Security (OffSec): https://www.offsec.com/blog/iis2bleed-when-an-http-sys-memory-leak-exposes-iis-secrets/
- The Hacker News: https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html
- BleepingComputer: https://bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce
- Security Affairs: https://securityaffairs.com/205069/hacking/iis2bleed-how-an-http-2-crash-in-windows-became-remote-code-execution-on-iis.html
- SOCRadar: https://socradar.io/blog/iis2bleed-cve-2026-145705-http-sys-iis-machinekey-leak/
- Security Affairs (22-CVE KEV batch): https://securityaffairs.com/205774/security/u-s-cisa-adds-a-record-breaking-22-vulnerabilities-to-its-known-exploited-vulnerabilities-catalog.html
- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
