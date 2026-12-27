# Threat Intelligence Report
## 2026-11-CISA-KEV-VMware-vCenter-AuthBypass
**Date:** 2026-11-23 | **Source:** Broadcom VMSA-2026-0009; CISA KEV | **Severity:** Critical | **Category:** Cloud-Security

## Executive Overview
CVE-2026-123890 is a critical authentication-bypass-using-an-alternate-path-or-channel vulnerability in VMware vCenter Server, the management plane that administers an entire vSphere virtualization estate. An unauthenticated attacker with network access to vCenter can bypass authentication outright. Broadcom rates the flaw Critical with a CVSS score of 9.8 and has published no workaround — the patch in VMSA-2026-0009 is the only remediation. CISA added the CVE to its KEV catalog on 2026-11-20 based on evidence of active exploitation.

## Technical Details

### Primary Finding — CVE-2026-123890 (KEV, actively exploited)
- **CVSS Score:** 9.8 (Critical)
- **Affected Vendor/Product:** Broadcom VMware vCenter Server. Related fixes issued the same cycle for VMware Cloud Foundation / SDDC Manager and VMware Tools.
- **Vulnerability Type:** Authentication Bypass Using an Alternate Path or Channel
- **Exploitation Status:** Actively exploited in the wild (CISA KEV, added 2026-11-20). Public reporting (securityonline.info sequence-of-events analysis) attributes activity to the ARMORY CASTLE / UNC5221 China-nexus cluster, with lateral movement following initial vCenter compromise.
- **Threat Actor Attribution:** ARMORY CASTLE (Mandiant); overlapping with UNC5221. This is the same cluster this program previously attributed to the BeyondTrust Remote Support case (CVE-2026-102764, logged 2026-10-19), making CVE-2026-123890 the second infrastructure-control-plane authentication-bypass campaign by this actor logged by this program within six weeks.
- **CISA Remediation Due Date:** Confirm against the live CISA KEV catalog entry — not independently confirmed to a specific date in secondary reporting reviewed for this report; this is a data-quality limitation, not a confirmed absence of a deadline.
- **Vendor Workaround:** None documented. Patch only.

## Affected Technology Context
vCenter Server is the single administrative console for an entire VMware virtualization estate: every ESXi host, VM, storage policy, and network configuration in scope is reachable from it. An authentication-bypass flaw at this layer is not a single-system compromise — it is root-level access to the virtualization control plane itself, with the same blast-radius logic this program has applied to Cisco ISE, Citrix NetScaler, and now a second ARMORY CASTLE target (BeyondTrust) earlier this year: compromise the thing that administers everything else, and everything else is in scope.

## Intelligence Source Links
- Broadcom VMSA-2026-0009: https://community.veeam.com/cyber-security-space-95/vmsa-2026-0009-critical-vcenter-auth-bypass-cve-2026-123890-cvss-9-8-plus-sddc-manager-and-vmware-tools-fixes-14335
- The Hacker News: https://thehackernews.com/2026/11/critical-vmware-vcenter-flaw-cvss-98.html
- SecurityWeek: https://securityweek.com/newly-patched-vmware-vcenter-flaw-exploited-as-zero-day-by-chinese-apt
- CSO Online: https://www.csoonline.com/article/4251012/critical-flaw-in-vmware-vcenter-allows-authentication-bypass-2.html
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
