# Threat Intelligence Report
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE
**Date:** 2026-12-09 | **Source:** Searchlight Cyber; Microsoft MSRC; CISA KEV; VulnCheck; Shadowserver | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-142748, nicknamed "NemesIIS" by discoverer Adam Kues of Searchlight Cyber, is a critical unauthenticated remote code execution vulnerability (CVSS 9.8) affecting Microsoft IIS running ASP.NET on the .NET Framework, across Windows Server 2012 through Windows Server 2025. The flaw allows code injection into dynamically compiled ASP.NET source via specially crafted characters in an HTTP request path, requiring no authentication, no privileges, and no user interaction. Exploitation began within 24 hours of public disclosure and reached internet-wide scale within days. CISA added the CVE to its KEV catalog on 2026-12-10 with a remediation due date of 2026-12-12, already elapsed as of this report.

## Technical Details

### Primary Finding — CVE-2026-142748 "NemesIIS" (KEV, actively exploited, patched)
- **CVSS Score:** 9.8 ("low complexity" per Microsoft)
- **Vulnerability Type:** Improper control over code generation / code injection. A specific CWE number was not published in the vendor advisory as reviewed for this report.
- **Affected Vendor/Product:** Microsoft IIS on ASP.NET/.NET Framework, Windows Server 2012 through Windows Server 2025.
- **Mechanism:** Under specific conditions, specially crafted characters in an HTTP request path insert attacker-controlled code into the source ASP.NET generates during dynamic (just-in-time) compilation.
- **Authentication Required:** None. Microsoft states unauthenticated attackers could potentially run arbitrary code.
- **Exploitation Preconditions:** Per VulnCheck researcher Seth Gibson, the input must pass http.sys and ASP.NET request-validation checks, which are reportedly easy to meet. The exploit requires a single request and executes in milliseconds, with an outcome that depends on a file Windows stores on the server (which varies by Windows version and patch history). Applications that set a modern TargetFramework value in web.config are not exploitable via this path; applications that do not set it — including the default IIS site and Windows Server Update Services (WSUS) — remain exposed.
- **Scale Observed:** GreyNoise recorded initial exploitation attempts beginning approximately 7:00 AM UTC the Wednesday after disclosure; Shadowserver reported large-scale exploitation attempts with payloads dropped; VulnCheck honeypots also recorded attempts. VulnCheck's internet-wide scanning identified at least two million internet-facing hosts running some version of IIS (patch-level distribution across that population is not confirmed). It remains unclear how many attempted exploits succeeded or which threat actors are involved.
- **CISA Remediation Due Date:** 2026-12-12 (FCEB agencies) — already passed as of this report's 2026-12-14 publication date.

### Discovery Method — AI-Assisted Vulnerability Research
The vulnerability was identified by Adam Kues of Searchlight Cyber using OpenAI's Daybreak models as part of the discovery process. This program notes the finding as its first logged instance of a critical, mass-exploited real-world vulnerability whose discovery involved AI-model assistance — relevant context for both offensive and defensive AI-capability tracking (cf. RR-177, RR-182).

### Patch Status
Fixed in the December 2026 Patch Tuesday release (2026-12-08). Organizations that have not yet applied the update remain exposed to ongoing mass exploitation.

### Interim Mitigations (for systems pending patch deployment)
- Disable legacy path handling in .NET (per VulnCheck guidance).
- Apply the Azure WAF custom rule Microsoft published for this CVE (relevant to IIS workloads fronted by Azure Application Gateway/Front Door with WAF).
- Set a modern TargetFramework value in affected applications' web.config where feasible as a partial compensating control, noting this does not apply to all exposed applications (e.g., the default IIS site, WSUS).

## Intelligence Source Links
- Dark Reading, active exploitation coverage: https://darkreading.com/vulnerabilities-threats/critical-microsoft-nemesiis-flaw-active-exploitation
- Invicti, technical vulnerability index: https://www.invicti.com/web-application-vulnerabilities/nemesiis-pre-authentication-remote-code-execution-in-microsoft-iis-and-asp-net-framework-cve-2026-142748
- Aikido Security, NemesIIS writeup: https://aikido.dev/blog/nemesiis
- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
