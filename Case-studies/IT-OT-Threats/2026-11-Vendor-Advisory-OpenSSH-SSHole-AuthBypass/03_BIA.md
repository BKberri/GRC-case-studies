# Business Impact Analysis
## 2026-11-Vendor-Advisory-OpenSSH-SSHole-AuthBypass

## Illustrative Organization Profile
An organization running Linux infrastructure or containerized workloads - particularly those built on Alpine Linux or other minimal container base images - with OpenSSH enabled in the affected configuration and reachable from the internet or from a broad internal network segment.

## Impact Assessment
| Impact Category | Description | Severity |
|---|---|---|
| Operational | Unauthorized shell access to affected hosts/containers, potentially at a privileged level, enabling lateral movement or service disruption | Critical |
| Financial | Incident response, forensic log review across potentially many affected containers/hosts, and remediation of any confirmed compromise | High |
| Data | Exposure of any data, secrets, or credentials accessible from a compromised host or container | High |
| Reputational | Limited direct reputational impact unless a confirmed compromise leads to a downstream customer-facing incident | Medium |
| Regulatory/Legal | Depends on what data or systems were reachable from compromised hosts; standard breach-notification analysis applies if confirmed compromise occurred | Medium |

## Recovery Objectives
| Objective | Target |
|---|---|
| RTO (Recovery Time Objective) | 12-24 hours (given the ~9-hour exploitation window already observed, this should be treated as an emergency patch) |
| RPO (Recovery Point Objective) | Last known-good configuration/authentication state prior to 2026-11-03 disclosure |
| MTTR (Mean Time to Recover) | 1-2 business days for patching and log review across affected fleets; longer for large containerized environments requiring image rebuilds |

## Regulatory Exposure
Regulatory exposure is contingent on what was actually accessible from any compromised host or container; organizations should complete log review before concluding no notification obligation exists, given the confirmed rapid exploitation timeline. No sector-specific regulatory trigger is inherent to this finding beyond standard breach-notification analysis.

## Business Continuity Considerations
Given SSH's role as the default remote-administration channel, organizations should ensure they have an alternative, verified-secure access path (e.g., cloud provider console access, out-of-band management) available in case SSH access must be temporarily disabled or restricted during remediation across affected hosts and container fleets.
