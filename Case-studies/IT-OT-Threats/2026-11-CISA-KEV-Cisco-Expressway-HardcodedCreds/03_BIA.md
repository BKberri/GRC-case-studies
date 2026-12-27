# Business Impact Analysis
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds

## Illustrative Scenario
An organization running clustered Cisco Expressway-C/Expressway-E devices with TLS Verify Mode enabled for clustering, providing firewall-traversal and remote-access connectivity for its video/collaboration platform.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | Root-level OS command execution exposes all data reachable from the compromised Expressway device, including call signaling and session metadata |
| **Integrity** | Severe | Root access allows arbitrary modification of device configuration, routing, and trust relationships within the collaboration cluster |
| **Availability** | High | Root compromise can be used to disable or disrupt the collaboration gateway, cutting off external video/voice connectivity |
| **Regulatory** | Medium-High | Collaboration infrastructure often carries call content and metadata subject to confidentiality and, in some sectors, recording-retention obligations |
| **Reputational** | Medium | Internet-facing infrastructure compromise is visible and raises questions about edge-device patch governance |
| **Financial** | Medium-High | Incident response, forensic review of a root-compromised edge device, and potential costs of restoring trust in the collaboration platform's edge infrastructure |

## Maximum Tolerable Downtime (MTD)
0-4 hours for emergency patch deployment; no interim workaround exists, so the organization must weigh continued exposure against a scheduled maintenance window.

## Recovery Priority
1. Upgrade all clustered Expressway-C/Expressway-E devices to X15.5.20 or later (or migrate off X14 and earlier releases).
2. Review Expressway logs for signs of command execution or unexpected cluster-session activity prior to patching.
3. Confirm whether any devices fall in the unconfirmed X15.5.4-X15.5.19 range and escalate to Cisco TAC for an explicit determination.
4. Review the companion hardening advisory for Cisco Unified CM and related voice products if the same organization runs that stack.
