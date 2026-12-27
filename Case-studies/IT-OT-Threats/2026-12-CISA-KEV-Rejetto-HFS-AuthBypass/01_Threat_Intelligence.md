# Threat Intelligence Report
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass
**Date:** 2026-11-30 | **Source:** CISA KEV; VulnCheck | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-61500 is a critical use-of-cryptographically-weak-PRNG vulnerability (CWE-338) in Rejetto HTTP File Server (HFS) versions 3.0.0 through 3.2.0. HFS derives its session-cookie signing key from the non-cryptographic `Math.random()` generator and discloses outputs of that generator to unauthenticated clients during the login flow. An attacker who collects a small number of login responses can reconstruct the generator's internal state, recover the signing key, forge a valid administrator session cookie, and obtain remote code execution via HFS's `server_code` configuration feature — all without authenticating. CISA added the CVE to its KEV catalog on 2026-11-30 and flagged it for mandatory forensic triage under BOD 26-04, with an FCEB remediation deadline of 2026-12-03.

## Technical Details

### Primary Finding — CVE-2026-61500 (KEV, actively exploited)
- **CVSS Score:** 9.8 (CVSS 3.1: AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H); 9.3 (CVSS 4.0)
- **CWE:** CWE-338 — Use of Cryptographically Weak Pseudo-Random Number Generator
- **Affected Vendor/Product:** Rejetto HTTP File Server (HFS), versions 3.0.0–3.2.0 (open-source component; fixed in 3.2.1)
- **Vulnerability Type:** Authentication bypass via predictable session-token forgery
- **Exploitation Status:** Actively exploited in the wild; CISA KEV-listed 2026-11-30; forensic triage required (BOD 26-04)
- **CISA Remediation Due Date:** 2026-12-03 (FCEB agencies)
- **Vendor Fix:** HFS 3.2.1 — https://github.com/rejetto/hfs/releases/tag/v3.2.1

### Attack Chain
1. Attacker sends login requests to a vulnerable HFS instance and collects the `Math.random()`-derived outputs the server discloses to unauthenticated clients during the login flow.
2. Attacker reconstructs the generator's internal state from a small number of samples (a well-known weakness of non-cryptographic PRNGs once enough outputs are observed).
3. Attacker derives the session-cookie signing key and forges a valid administrator session cookie — no credentials or prior authentication required.
4. Attacker uses the forged admin session to invoke HFS's `server_code` configuration feature, which executes attacker-supplied code on the host.

### Exploitation and Threat-Actor Context
- VulnCheck's Canary Intelligence honeypots first observed reconnaissance activity in early October 2026 — small-scale probing from a single China Telecom IP address against deployments in Japan and the United States.
- GreyNoise subsequently attributed a threat cluster it tracks as **GT13** to actively abusing CVE-2026-61500, using compromised Rejetto HFS servers as operational relay infrastructure in a campaign that compromised Check Point Security management servers at 22 organizations between 2026-10-17 and 2026-11-02.
- Shadowserver's internet-exposure scan counts over 900 internet-reachable HFS instances, with the largest concentrations in China (205) and the United States (121); the count does not distinguish honeypots from production systems already secured.

## Intelligence Source Links
- CISA KEV Catalog entry: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-61500
- NVD: https://nvd.nist.gov/vuln/detail/cve-2026-61500
- VulnCheck advisory: https://www.vulncheck.com/advisories/rejetto-hfs-session-forgery-via-predictable-signing-key
- GreyNoise, Check Point intrusion campaign: https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign
- BleepingComputer, "CISA orders federal agencies to patch HFS servers by Thursday": https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday
- Vendor fix (GitHub release v3.2.1): https://github.com/rejetto/hfs/releases/tag/v3.2.1
