# Plan of Action & Milestones (POA&M)
## 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass
**Date Opened:** 2026-11-02 | **Source:** AWS Security Bulletin 2026-154-AWS | **Risk Rating:** High | **Target Closure:** 2026-11-16

## POA&M Table
| Item ID | Weakness / Finding | Affected System | Control Reference | Responsible Role | Planned Action | Milestone 1 | Milestone 2 | Milestone 3 | Target Date | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| POA-202611-001 | Model-controlled masking parameter discloses secrets in clear text (CVE-2026-115415) | `strands-agents-tools` deployments using the environment tool | NIST 800-53 AC-3 | AI/Platform Engineering Lead | Upgrade to strands-agents-tools 0.8.6+ | 2026-11-03: Inventory all Strands Agents deployments using the environment tool | 2026-11-06: Upgrade all instances | 2026-11-09: Verify the environment tool no longer accepts a model-supplied masking override (test) | 2026-11-09 | Open |
| POA-202611-002 | Potential clear-text credential exposure prior to upgrade | Any agent host that loaded the pre-0.8.6 environment tool | NIST 800-53 IA-5 | Security / Cloud Engineering | Rotate all cloud, package-registry, and AI-tool credentials present in the affected agent environments | 2026-11-04: Identify every credential present in affected agent host environments | 2026-11-09: Rotate all identified credentials | 2026-11-11: Confirm rotation and monitor for use of old credentials | 2026-11-11 | Open |
| POA-202611-003 | Long-lived credentials stored in AI-agent host process environments | Any AI-agent integration across the organization | NIST AI RMF MANAGE 2.1; NIST 800-53 IA-5 | AI Governance | Establish a standard requiring short-lived, scoped credentials fetched at point of use rather than stored in agent host environments | 2026-11-10: Audit current AI-agent credential-storage patterns | 2026-11-16: Document the short-lived-credential standard | 2026-11-16: Present standard at next architecture review | 2026-11-16 | Open |

## Remediation Narrative
Upgrade every deployment of `strands-agents-tools` that loads the environment tool to version 0.8.6 or later, where the masking control is locked to the operator. Because this flaw could be triggered without the operator's knowledge or any alert being raised, treat credential rotation as mandatory for every affected environment rather than conditioning it on confirmed exploitation. The durable fix is architectural, not the version bump alone: remove long-lived credentials from AI-agent host environments wherever a short-lived, scoped alternative exists.

## Compensating Controls
Until the upgrade is confirmed across all instances, remove the environment tool from any agent's available toolset where it is not strictly required, and avoid storing long-lived cloud credentials or API keys in the process environment of any agent host, regardless of which tools it loads.

## Verification & Closure Criteria
Closure requires: (1) confirmed upgrade of every strands-agents-tools instance using the environment tool to 0.8.6 or later; (2) a documented test confirming the environment tool no longer honors a model-supplied masking override; (3) completed rotation of every credential identified as present in an affected agent's environment; (4) the short-lived-credential standard documented and presented at the next AI-agent architecture review.
