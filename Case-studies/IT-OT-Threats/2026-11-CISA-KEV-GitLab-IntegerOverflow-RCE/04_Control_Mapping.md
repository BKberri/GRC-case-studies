# Control Mapping
## 2026-11-CISA-KEV-GitLab-IntegerOverflow-RCE

## Applicable Frameworks
NIST CSF 2.0 and NIST 800-53 Rev 5 for the vulnerability-management and input-validation control failures; ISO 27001 for cloud/self-hosted service security; CIS Controls v8 for prioritized remediation guidance.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST 800-53 | SI-10 | Information Input Validation | Direct root cause - unbounded integer handling in regex validation | Gap (vendor, now fixed) |
| NIST 800-53 | SI-2 | Flaw Remediation | Organization's patch-deployment speed is the only control once the flaw is public | Recommended standing control |
| NIST 800-53 | RA-5 | Vulnerability Monitoring and Scanning | Confirms the need for KEV-catalog monitoring specifically, not just general CVE feeds, given CISA's active-exploitation confirmation | Recommended standing control |
| NIST CSF 2.0 | PR.PS-02 | Software is maintained, replaced, and patched | Primary mitigation is timely upgrade to 19.2.8 / 19.3.5 / 19.4.2 | Gap until patched |
| ISO 27001 | A.8.28 | Secure Coding | Vendor-side secure-coding gap in regex/overflow handling | Gap (vendor, now fixed) |
| CIS Controls v8 | Control 16 | Application Software Security | Reinforces secure-development-lifecycle review for self-hosted DevOps platforms | Applicable |
| CIS Controls v8 | Control 7 | Continuous Vulnerability Management | Direct remediation action: patch within the organization's emergency-patch SLA | Applicable |

## Control Narrative
This finding is, at its core, an input-validation defect (SI-10) in a platform that by design holds some of an organization's most sensitive artifacts: source code, build secrets, and deployment credentials. The control gap is not unique to GitLab; it reinforces a standing principle this program has applied to other self-hosted, internet-facing DevOps and infrastructure platforms (Jenkins, GitLab's own prior KEV entries, Citrix, Check Point): CVSS 9-10 unauthenticated findings on internet-reachable administrative or developer-facing infrastructure demand an emergency-patch SLA shorter than the organization's standard cadence, and should be paired with CI/CD secret rotation as a default response rather than a conditional one, given how often these platforms hold standing credentials to production systems.
