# Plan of Action & Milestones (POA&M)
## 2026-11-Vendor-Advisory-OpenSSH-SSHole-AuthBypass
**Date Opened:** 2026-11-03 | **Source:** OpenSSH Vendor Advisory | **Risk Rating:** Critical | **Target Closure:** 2026-11-17

## POA&M Table
| Item ID | Weakness / Finding | Affected System | Control Reference | Responsible Role | Planned Action | Milestone 1 | Milestone 2 | Milestone 3 | Target Date | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| POA-202611-010 | Authentication bypass in affected OpenSSH configuration ("SSHole") | Linux hosts and containers, especially Alpine-based images | NIST 800-53 IA-2 | IT/Platform Engineering Lead | Patch or reconfigure all affected OpenSSH deployments | 2026-11-06: Inventory all hosts/containers with affected OpenSSH configuration | 2026-11-10: Patch/reconfigure all identified instances | 2026-11-12: Verify remediation across fleet | 2026-11-12 | Open |
| POA-202611-011 | Possible undetected exploitation during the ~9-hour post-disclosure window and beyond | All internet-reachable affected hosts | NIST 800-53 AU-6 | Security Operations | Review authentication logs for anomalous SSH access since 2026-11-03 | 2026-11-07: Pull authentication logs for affected hosts | 2026-11-11: Complete log review | 2026-11-14: Document findings and close or escalate | 2026-11-14 | Open |
| POA-202611-012 | Container build pipelines lack patch-verification for base-image OpenSSH version | CI/CD container build pipelines | CIS Control 4 | DevOps / Platform Engineering | Add automated patch-version verification for OpenSSH in container build pipelines | 2026-11-12: Define patch-verification build-gate requirements | 2026-11-17: Implement and test build-gate | 2026-11-17: Roll out to all active pipelines | 2026-11-17 | Open |

## Remediation Narrative
Patch or reconfigure every affected OpenSSH deployment immediately, prioritizing internet-reachable hosts and Alpine-based container images given their disproportionate exposure. Given the roughly nine-hour window already observed between disclosure and mass exploitation, authentication log review should proceed in parallel with patching rather than after it, and any anomalous access identified should be escalated to incident response rather than treated as a routine finding.

## Compensating Controls
Until all affected instances are confirmed patched, restrict SSH access to a trusted network, VPN, or bastion host wherever operational workflow allows, and increase monitoring sensitivity for anomalous authentication patterns on internet-reachable SSH services.

## Verification & Closure Criteria
Closure requires: (1) confirmed patch or reconfiguration of every affected OpenSSH instance; (2) completed authentication-log review for the post-disclosure window with no unresolved anomalies; (3) implemented and validated patch-verification build-gate in container build pipelines; (4) confirmation that any identified compromise has been fully remediated.
