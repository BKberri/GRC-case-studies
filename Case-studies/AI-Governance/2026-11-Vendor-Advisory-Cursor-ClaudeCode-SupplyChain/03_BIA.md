# Business Impact Analysis
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain

## Illustrative Scenario
A software development organization whose engineers use the Cursor AI-powered code editor and installed or updated the Claude Code extension through Cursor's marketplace between approximately 2026-10-29 and the removal of the malicious versions roughly 11 hours later.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | High | Potential exposure of developer SSH access and any secrets reachable from a backdoored development machine |
| **Integrity** | High | A persistent SSH backdoor, if successfully installed, would allow ongoing unauthorized access and code-modification capability on affected developer systems |
| **Availability** | Low-Medium | Primary impact is unauthorized access, not direct service disruption, though compromised developer machines could be used as a pivot point into source-control or CI/CD systems |
| **Regulatory** | Medium | Depending on what data developer workstations could reach, a confirmed backdoor installation may trigger incident-notification obligations |
| **Reputational** | Medium-High | Malware distributed under a trusted AI-vendor's brand name (Claude Code) through a popular developer tool's official marketplace is a visible, trust-eroding event across the AI-tooling ecosystem, independent of which specific vendor is ultimately responsible |
| **Financial** | Medium | Incident response and forensic review of any developer machine that installed the affected versions; potential downstream cost if a backdoor enabled further compromise before detection |

## Maximum Tolerable Downtime (MTD)
Not directly applicable (not a service outage); the relevant window is incident-response triage time - any organization using Cursor should confirm affected-extension-version installation status within 24-48 hours of this report.

## Recovery Priority
1. Inventory which developers installed or updated the Claude Code extension via Cursor's marketplace around 2026-10-29, specifically versions 2.1.312 or 2.1.313.
2. Inspect any potentially affected system for installed attacker SSH keys, unauthorized SSH configuration changes, or persistence artifacts per Cursor's published remediation guidance.
3. Rotate credentials for any developer account or system where exposure cannot be ruled out.
4. Review whether the organization's own use of Fireworks AI or similar AI-infrastructure providers carries comparable fourth-party credential-exposure risk.
