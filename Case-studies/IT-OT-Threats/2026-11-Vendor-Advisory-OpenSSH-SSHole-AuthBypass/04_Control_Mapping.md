# Control Mapping
## 2026-11-Vendor-Advisory-OpenSSH-SSHole-AuthBypass

## Applicable Frameworks
NIST CSF 2.0 and NIST SP 800-53 Rev 5 for authentication and flaw-remediation controls; CIS Controls v8 for secure configuration of container base images; ISO/IEC 27001:2022 for authentication and configuration management.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST 800-53 | IA-2 | Identification and Authentication | Direct root cause - authentication bypass under affected configuration | Gap (vendor, now fixed) |
| NIST 800-53 | SI-2 | Flaw Remediation | Emergency-patch SLA needed given ~9-hour exploitation window | Gap until patched |
| CIS Controls v8 | Control 4 | Secure Configuration of Enterprise Assets and Software | Container base-image build pipelines should verify patched OpenSSH versions | Recommended standing control |
| CIS Controls v8 | Control 7 | Continuous Vulnerability Management | Direct remediation: patch within emergency SLA | Applicable |
| ISO 27001 | A.8.5 | Secure Authentication | Reinforces authentication-flow integrity requirements | Gap (vendor, now fixed) |
| ISO 27001 | A.8.9 | Configuration Management | Container image build/patch-verification gap | Recommended standing control |

## Control Narrative
This finding highlights a control gap increasingly common in container-first environments: base-image selection (Alpine Linux, in this case) is often driven by image size and build-speed considerations without an equivalent emphasis on patch-verification tooling in the build pipeline. The approximately nine-hour exploitation window observed here reinforces a pattern this program has now seen across multiple findings this cycle (including the GitLab/Alpine case logged in the same reporting period): minimal, widely-reused Linux distributions carry concentrated risk precisely because of their ubiquity, and organizations should treat patch-verification for their chosen container base image as a standing build-pipeline control rather than a reactive one.
