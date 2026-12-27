# Control Mapping
## 2026-11-CISA-Advisory-IndustrialRefrigeration-ColdChain

## Applicable Frameworks
IEC 62443 for OT-specific zone/conduit segmentation and authentication controls; NIST CSF 2.0 and NIST SP 800-53 Rev 5 for identity, boundary-protection, and monitoring controls; ISO/IEC 27001:2022 for network segregation.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| IEC 62443 | SR 1.1/1.2 | Identification and Authentication Control | Weak/default OT remote-access credentials is the confirmed initial-access vector | Gap |
| IEC 62443 | Zone/Conduit Model | Network Segmentation | Core advisory finding: inadequate IT/OT segmentation in victim environments | Gap |
| NIST 800-53 | IA-5 | Authenticator Management | Direct remediation: enforce strong, unique OT remote-access credentials and MFA | Gap |
| NIST 800-53 | SC-7 | Boundary Protection | Direct remediation: segment OT control planes from IT/remote-access entry points | Gap |
| NIST CSF 2.0 | DE.CM-01 | Network Monitoring | Recommended: monitor and alert on anomalous OT setpoint/configuration changes | Recommended standing control |
| ISO 27001 | A.8.22 | Segregation of Networks | Reinforces IT/OT segmentation as a baseline control | Gap |

## Control Narrative
This advisory reinforces a pattern long recognized in OT/ICS security guidance but still inconsistently implemented in practice: industrial control environments connected to the internet for remote-monitoring convenience require the same - or stronger - authentication rigor as any internet-facing IT system, plus a segmentation boundary (IEC 62443 zones and conduits) that prevents a single compromised credential from reaching safety-relevant control functions. The advisory's physical/safety consequence class (food spoilage, hazardous refrigerant conditions) elevates this beyond a typical confidentiality/availability finding into a control gap with direct life-safety and product-integrity implications, and should be prioritized accordingly by any organization with internet-reachable industrial refrigeration assets.
