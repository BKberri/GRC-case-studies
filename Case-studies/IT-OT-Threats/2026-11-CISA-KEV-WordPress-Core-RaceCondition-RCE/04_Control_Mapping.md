# Control Mapping
## 2026-11-CISA-KEV-WordPress-Core-RaceCondition-RCE

## Applicable Frameworks
NIST CSF 2.0 and NIST SP 800-53 Rev 5 for patch-management and input-validation controls; CIS Controls v8 for vulnerability management and application security; ISO/IEC 27001:2022 for technical vulnerability management.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST 800-53 | SI-2 | Flaw Remediation | Direct remediation: patch WordPress Core on every managed site | Gap until patched |
| NIST 800-53 | SI-10 | Information Input Validation | Root-cause race condition in file-handling logic | Gap (vendor, now fixed) |
| NIST CSF 2.0 | PR.PS-02 | Software is maintained, replaced, and patched | Reinforces the need for inventory-wide patch compliance across all WordPress properties | Recommended standing control |
| CIS Controls v8 | Control 7 | Continuous Vulnerability Management | Automated patch-compliance monitoring across full WordPress site inventory | Recommended standing control |
| CIS Controls v8 | Control 16 | Application Software Security | Reinforces secure file-handling review for widely-deployed CMS platforms | Applicable |
| ISO 27001 | A.8.8 | Management of Technical Vulnerabilities | Reinforces the need for a documented vulnerability-management process covering all CMS instances | Recommended standing control |

## Control Narrative
This finding's severity is driven primarily by scale rather than technical sophistication: WordPress's market dominance means that even a configuration-conditional vulnerability produces a very large absolute number of exploitable, internet-reachable targets, and a correspondingly high volume of opportunistic automated scanning. The control gap this exposes most clearly is inventory completeness - organizations that know about and patch their primary WordPress site but lack visibility into smaller, legacy, or departmentally-managed WordPress properties carry a standing risk that this kind of mass-scanning campaign will find and exploit precisely those overlooked instances.
