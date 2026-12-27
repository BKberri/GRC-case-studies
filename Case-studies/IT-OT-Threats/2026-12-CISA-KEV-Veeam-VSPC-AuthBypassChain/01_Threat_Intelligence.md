# Threat Intelligence Report
## 2026-12-CISA-KEV-Veeam-VSPC-AuthBypassChain
**Date:** 2026-12-16 (KEV listing) / 2026-12-07 (program initial logging as register-only, RR-180) | **Source:** Veeam Security Advisory (KB4893); Canadian Centre for Cyber Security; CISA KEV; TheHackerNews | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-58072 and CVE-2026-58073 are a chainable pair of vulnerabilities in Veeam Service Provider Console (VSPC) — the management-plane platform MSPs and enterprise backup teams use to administer backup infrastructure across managed tenants. CVE-2026-58072 is a path-traversal flaw (CWE-22) enabling arbitrary file write on the VSPC management server, escalating to remote code execution; CVE-2026-58073 is an authentication-bypass flaw (CWE-288) allowing an unauthenticated attacker to impersonate a managed backup agent and obtain that agent's credentials. Veeam patched both in August 2026 via KB4893. This program first logged the pair as a register-only finding on 2026-12-07 (RR-180) based on independent confirmation of active ransomware-actor exploitation by the Canadian Centre for Cyber Security, ahead of any CISA KEV listing. On 2026-12-16, CISA formally added both CVEs to its Known Exploited Vulnerabilities catalog as part of a 22-CVE batch, confirming the exploitation this program had already flagged and triggering a federal remediation deadline of 2026-12-19. This case is accordingly upgraded from a register-only entry to a full case-study bundle, consistent with this program's register-to-bundle upgrade precedent (cf. RR-163 Optimizely, November 2026).

## Technical Details

### Primary Finding — CVE-2026-58072 / CVE-2026-58073 (KEV-confirmed 2026-12-16, patched August 2026)
- **CVSS Score:** 9.0 (CVE-2026-58072, path traversal / arbitrary file write) and 9.5 (CVE-2026-58073, authentication bypass) per the 22-CVE KEV batch reporting
- **Vulnerability Type:** CVE-2026-58072 — path traversal (CWE-22) on the VSPC management server enabling arbitrary file write, escalating to remote code execution. CVE-2026-58073 — improper authentication (CWE-288) allowing an unauthenticated attacker to impersonate a managed backup agent's identity and obtain that agent's credentials.
- **Affected Vendor/Product:** Veeam Service Provider Console (versions addressed by KB4893, patched August 2026). VSPC 9.4 reportedly became generally available 2026-12-15, though secondary reporting at the time of this update could not independently confirm the exact build that remediates these two CVEs — a data-quality caveat carried over from this program's initial RR-180 logging.
- **Exploitation Method:** VSPC centrally manages backup agents across every tenant/customer environment a Veeam MSP or enterprise backup team administers. An attacker exploiting CVE-2026-58072 gains code execution on the management server itself; an attacker exploiting CVE-2026-58073 impersonates any managed agent to steal its credentials, which can be leveraged to pivot into the backup infrastructure of every tenant that agent serves — a management-plane compromise with multi-tenant blast radius.
- **Exploitation Status:** Independently confirmed under active ransomware-actor exploitation by the Canadian Centre for Cyber Security as of this program's initial 2026-12-07 logging; formally added to CISA's KEV catalog 2026-12-16 (as part of a 22-CVE batch also including SAP NetWeaver, Cisco ASA/FTD, and IIS2Bleed — see companion case studies), confirming and escalating the exploitation status this program had already flagged nine days earlier.
- **CISA Remediation Due Date:** 2026-12-19 (FCEB agencies), per the 2026-12-16 KEV addition.

### Why This Case Was Upgraded From Register-Only to a Full Bundle
This program's standing practice (per Section 7 of its governing methodology) is to build a full case-study bundle only where the finding meets this program's relevance/severity threshold at time of initial logging, and to upgrade a register-only entry to a full bundle when exploitation is independently confirmed or expands (as RR-180's own Notes field anticipated on 2026-12-07: "a full case-study bundle is a strong candidate for next period if exploitation is further confirmed or expands"). The 2026-12-16 CISA KEV addition is exactly that confirmation/expansion event, and the multi-tenant management-plane blast radius of a backup-infrastructure compromise — precisely the ransomware-precursor pattern this program has flagged repeatedly in 2026 (cf. Mitel MiCollab AWV, Optimizely OPTIMJACK) — warrants the fuller analytical treatment a bundle provides.

## Intelligence Source Links
- The Hacker News: https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html
- BleepingComputer: https://bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august
- n-able: https://www.n-able.com/blog/reported-exploitation-of-unpatched-veeam-service-provider-console-servers-heres-what-to-know
- Field Effect: https://fieldeffect.com/blog/veeam-service-provider-console-vulnerabilities
- Rescana: https://www.rescana.com/post/veeam-service-provider-console-cve-2026-58072-and-cve-2026-58073-reported-exploited-update-now
- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
