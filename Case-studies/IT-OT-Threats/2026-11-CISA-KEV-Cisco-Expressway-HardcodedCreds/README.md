# 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds
**Date:** 2026-11-23 | **Source:** Cisco Security Advisory cisco-sa-vcs-static-cred-hr7EWZ8t; CISA KEV (added 2026-11-20) | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
Cisco Expressway Series (Expressway-C core and Expressway-E edge, virtual and appliance) provides firewall traversal and secure remote-access connectivity for Cisco video/collaboration deployments. CVE-2026-76466 (CVSS 9.8) lets an unauthenticated, remote attacker with network access to a clustered Expressway device execute arbitrary operating-system commands as root. Cisco's own advisory attributes the root cause to persistent cookies combined with insufficient client-certificate validation when TLS Verify Mode is enabled for clustering — a certificate-validation and session-handling defect that CISA's and a national CERT's public notices both characterize at a higher level as "use of hard-coded credentials" (CWE-798). Cisco first disclosed the flaw on 2026-10-21 with no workaround and a fixed release (X15.5.20); CISA added it to the KEV catalog on 2026-11-20, confirming evidence of active exploitation that was not present at original disclosure.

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
- **CVE/Advisory ID:** CVE-2026-76466 (Cisco cisco-sa-vcs-static-cred-hr7EWZ8t; CISA KEV)
- **CVSS Score:** 9.8 (Critical)
- **Affected Technology:** Cisco Expressway-C (Core) and Expressway-E (Edge), virtual and appliance, when configured in a cluster. Affected releases: X14 and earlier (migrate to a fixed release); X15.5.3 and earlier (fixed in X15.5.20). No row published by Cisco for X15.5.4-X15.5.19 — confirm directly with Cisco for that range.
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** CISA KEV-listed 2026-11-20 (new information this reporting period) confirming active exploitation; Cisco's original 2026-10-21 advisory stated PSIRT was not aware of public exploitation at disclosure.
- **CISA Remediation Due Date:** Confirm against the live CISA KEV catalog entry.
- **Vendor workaround:** None. Upgrade to a fixed release is the only remediation.
- **Data-quality caveat:** CISA's and a national CERT's public notices label this CWE-798 ("hard-coded credentials"); Cisco's own advisory describes the root cause as persistent cookies plus unvalidated client certificates during TLS-enabled clustering. Both point to the same CVE and the same fixed release; this report follows Cisco's own technical description while retaining the KEV catalog's classification label for register consistency.

## Related Cases
This is this program's sixth distinct Cisco-product KEV finding logged in 2026 (cf. BroadWorks, ISE, Secure Email Gateway, SD-WAN, FMC), continuing a pattern of recurring Cisco infrastructure/collaboration-platform findings this program tracks as a standing elevated-risk vendor category. Unlike the prior Cisco findings, this flaw's disclosure (2026-10-21) predates its KEV listing (2026-11-20) by a month, logged this period per this program's no-silent-drop practice: the new, actionable information this week is confirmed active exploitation, not the original disclosure.
