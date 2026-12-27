# Threat Intelligence Report
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds
**Date:** 2026-11-23 | **Source:** Cisco Security Advisory; CISA KEV | **Severity:** Critical | **Category:** IT-OT-Threats

## Executive Overview
CVE-2026-76466 is a critical, CVSS-9.8 remote-code-execution flaw in Cisco Expressway Series collaboration-infrastructure devices. An unauthenticated remote attacker with network access to a clustered Expressway device can execute arbitrary operating-system commands as root. Cisco disclosed the flaw on 2026-10-21 alongside two related hardening advisories, stating at that time it had no evidence of exploitation. CISA added the CVE to its KEV catalog on 2026-11-20, confirming that evidence of active exploitation has since emerged.

## Technical Details

### Primary Finding - CVE-2026-76466 (KEV, actively exploited)
- **CVSS Score:** 9.8 (Critical). Vector: AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H (network vector, low attack complexity, no privileges or user interaction required, high impact to confidentiality/integrity/availability).
- **Affected Vendor/Product/Version:** Cisco Expressway-C (Core) and Expressway-E (Edge), virtual and appliance. X14 and earlier: migrate to a fixed release. X15.5.3 and earlier: fixed in X15.5.20. Cisco's published table has no row for X15.5.4-X15.5.19 - affected status for that range is unconfirmed in reporting reviewed.
- **Vulnerability Type:** Cisco's advisory attributes the root cause to the use of persistent cookies combined with insufficient validation of client certificates when TLS Verify Mode is enabled for clustering, allowing an attacker in possession of the cookie to execute commands as root (CWE-798, per CISA/KEV classification, though Cisco's own cause sentence describes a certificate-validation/session-handling defect rather than a literal embedded static credential).
- **Precondition:** The affected Expressway device must be configured in a cluster with TLS Verify Mode enabled for clustering.
- **Exploitation Status:** Actively exploited as of CISA's 2026-11-20 KEV addition. At original disclosure (2026-10-21), Cisco PSIRT stated it was not aware of public announcements or malicious use.
- **Threat Actor Attribution:** Not named in reporting reviewed as of this sweep.
- **Related findings in the same advisory cycle:** A companion hardening advisory addressed 8 additional lower-severity Expressway issues (CVE-2026-76490 through 76497, CVSS 7.8-8.6, found via internal testing including use of frontier AI models, not known to be exploited); a separate advisory addressed 8 issues across Cisco Unified CM and related voice-collaboration products (CVE-2026-76473 through 76481, up to CVSS 9.8), not in scope for this KEV-driven case but relevant to any organization running the same Cisco UC stack.
- **CISA Remediation Due Date:** Confirm against the live CISA KEV catalog entry - not independently confirmed to a specific date in secondary reporting reviewed.
- **Vendor Workaround:** None. Cisco states there is no workaround; upgrade to the fixed release is the only remediation path.

## Affected Technology Context
Expressway Series devices sit at the network edge, handling firewall traversal and secure remote access for video/collaboration traffic - by design, they are reachable from outside the internal network perimeter. A root-level, unauthenticated RCE in an edge-facing collaboration gateway gives an attacker both an initial-access foothold and, in clustered deployments, a pivot point toward the rest of the collaboration estate.

## Intelligence Source Links
- Cisco Security Advisory (cisco-sa-vcs-static-cred-hr7EWZ8t): https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-vcs-static-cred-hr7EWZ8t
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- dev.to weekly KEV roundup (16-22 Nov 2026): https://dev.to/devaland/actively-exploited-this-week-9-new-cisa-kev-entries-16-november-to-22-november-2026-49al
