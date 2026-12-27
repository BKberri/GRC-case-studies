# Threat Intelligence Report
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS
**Date:** 2026-12-07 | **Source:** Proofpoint; Microsoft MSRC; CISA KEV | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-145693 is a cross-site scripting (XSS) vulnerability in Outlook Web Access (OWA) on on-premises Microsoft Exchange Server, publicly disclosed and confirmed under active exploitation on 2026-12-07. An unauthenticated attacker emails a specially crafted message to a target mailbox; when the recipient opens it in OWA and certain interaction conditions are met, attacker-supplied JavaScript executes in the browser, within the victim's authenticated OWA session. CISA added the CVE to its KEV catalog on 2026-12-08 with a federal remediation due date of 2026-12-10, which has already elapsed as of this report with no permanent patch available.

## Technical Details

### Primary Finding — CVE-2026-145693 (KEV, actively exploited, unpatched)
- **CVSS Score:** 9.3
- **Vulnerability Type:** Cross-site scripting (XSS) via a crafted email rendered in OWA; Microsoft's advisory also characterizes the flaw as enabling spoofing. A specific CWE number was not published in the vendor advisory as of this report.
- **Affected Vendor/Product:** On-premises Exchange Server Subscription Edition (SE), any update level; Exchange 2016 and 2019 (both out of support — Microsoft states these should be treated as permanently vulnerable). Exchange Online is not affected.
- **Exploitation Method:** An unauthenticated attacker sends a crafted email to a target mailbox. If the recipient opens the message in OWA and meets certain interaction conditions, attacker-controlled JavaScript executes in the browser session, allowing the attacker to read or send mail as that user — effectively a session/account-level compromise mediated through the browser rather than the Exchange server itself.
- **Discoverer:** Proofpoint researcher Gregory Lesnewich.
- **Exploitation Status:** Actively exploited in the wild; CISA KEV-listed 2026-12-08.
- **CISA Remediation Due Date:** 2026-12-10 (FCEB agencies) — already passed as of this report's 2026-12-14 publication date.

### Patch Status
No permanent fix exists. Microsoft states a security update for Exchange SE is in development with no committed release date. December 2026 Patch Tuesday (2026-12-08) shipped fixes for several other Exchange CVEs (CVE-2026-118158, CVE-2026-132575, CVE-2026-132569, CVE-2026-132572) but did not include a fix for CVE-2026-145693.

### Mitigations (interim only — not a substitute for a patch)
- **Exchange Emergency Mitigation (EM) Service (recommended path):** Microsoft has published an EM Service mitigation that applies automatically to Exchange SE servers that have the EM Service enabled and are running the June 2026 cumulative update or later. Servers on older builds cannot receive new EM mitigations and must use EOMT instead.
- **Exchange On-premises Mitigation Tool (EOMT):** For servers that cannot use the EM Service (e.g., air-gapped systems). Run the latest EOMT release from an elevated Exchange Management Shell using the CVE-2026-42897 mitigation parameter — the same mitigation path used for a prior Exchange CVE, which also covers this flaw.
- Servers that already have the CVE-2026-42897 mitigation applied are already covered for this CVE.
- **Known mitigation side effects:** The mitigation does not protect OWA sessions accessed via Internet Explorer or Edge IE mode; it can cause OWA Print Calendar failures and prevent inline images from displaying in the reading pane.
- Verify mitigation status with the Exchange Health Checker script.

## Intelligence Source Links
- Help Net Security, initial disclosure: https://www.helpnetsecurity.com/2026/12/07/exchange-server-zero-day-cve-2026-145693-exploited/
- Security Affairs, CISA KEV addition: https://securityaffairs.com/204892/hacking/u-s-cisa-adds-microsoft-exchange-server-flaw-to-its-known-exploited-vulnerabilities-catalog.html
- CrowdStrike, December 2026 Patch Tuesday analysis: https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/
- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
