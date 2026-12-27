# Business Impact Analysis
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass

## Illustrative Scenario
An organization running an internet-reachable Rejetto HFS instance (version 3.0.0–3.2.0) for internal or external file sharing, unaware that the server's session-signing mechanism is cryptographically forgeable.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | Forged admin access exposes every file hosted on the server and any credentials or configuration data accessible from it |
| **Integrity** | Severe | RCE via `server_code` allows arbitrary code execution on the host, including modification of hosted files or installation of persistence mechanisms |
| **Availability** | High | An attacker with RCE can disrupt or disable the file-sharing service, and — per the GT13 pattern — repurpose the host as relay infrastructure, consuming resources and bandwidth |
| **Regulatory** | Medium-High | Depends on data classification of files hosted; any regulated data (PII, financial, health) on a compromised HFS instance triggers standard breach-notification analysis |
| **Reputational** | Medium-High | Confirmed use of compromised HFS infrastructure as a relay for attacks against third parties (Check Point management servers) creates secondary liability exposure if an organization's compromised instance is used to attack others |
| **Financial** | Medium-High | Incident response, forensic triage (mandatory for FCEB under BOD 26-04), and potential downstream liability if the compromised instance was used as attack infrastructure against a third party |

## Maximum Tolerable Downtime (MTD)
0–3 days — aligns with CISA's FCEB remediation deadline of 2026-12-03 (three business days from KEV listing); any internet-exposed instance should be patched or taken offline within this window regardless of sector.

## Recovery Priority
1. Upgrade all Rejetto HFS instances to version 3.2.1 or later immediately.
2. Where immediate upgrade is not feasible, remove internet exposure (restrict to internal network access only) as an interim compensating control.
3. Conduct forensic triage per CISA/BOD 26-04 guidance to determine whether compromise occurred prior to patching — assume compromise for any internet-exposed instance that cannot be definitively cleared, given the attack's limited forensic footprint.
4. Review outbound network activity from any HFS host for evidence of use as relay/pivot infrastructure, cross-referencing GreyNoise's GT13 indicators where available.
