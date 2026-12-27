# Business Impact Analysis
## 2026-11-CISA-Advisory-IndustrialRefrigeration-ColdChain

## Illustrative Organization Profile
A food and beverage, cold-chain logistics, or pharmaceutical storage operator running internet-reachable industrial refrigeration or cold-storage OT controllers, with remote-access services (VPN, RDP, or vendor remote-monitoring portals) bridging IT and OT environments without full network segmentation.

## Impact Assessment
| Impact Category | Description | Severity |
|---|---|---|
| Operational | Loss of control over refrigeration setpoints; potential equipment damage from manipulated compressor/defrost cycling | Critical |
| Financial | Spoiled inventory (food or pharmaceutical product loss), equipment repair, incident response, and remediation costs | Critical |
| Safety | Potential hazardous-refrigerant (e.g., ammonia) release or unsafe operating conditions if safety interlocks are bypassed or alarms disabled | Critical |
| Regulatory/Legal | Food-safety (FDA/USDA-equivalent) and pharmaceutical cold-chain regulatory exposure if product integrity cannot be assured; potential mandatory reporting obligations | High |
| Reputational | Public food-safety or pharmaceutical cold-chain failure linked to a cyber intrusion carries significant reputational and supply-chain trust impact | High |

## Recovery Objectives
| Objective | Target |
|---|---|
| RTO (Recovery Time Objective) | Immediate (safety-relevant OT function; manual override/failsafe procedures should restore safe operation within hours) |
| RPO (Recovery Point Objective) | Last verified-safe setpoint/configuration state prior to detected anomalous access |
| MTTR (Mean Time to Recover) | Hours for immediate safety restoration; days to weeks for full credential/segmentation remediation across all affected sites |

## Regulatory Exposure
Organizations in food production, distribution, or pharmaceutical cold-chain roles may face food-safety or pharmaceutical-handling regulatory obligations if product integrity cannot be assured following a confirmed intrusion, independent of any data-breach notification requirement. This advisory's physical/safety consequence class distinguishes it from typical IT-breach regulatory exposure and should be evaluated against sector-specific (food safety, pharmaceutical handling) regulatory frameworks, not solely data-protection law.

## Business Continuity Considerations
Organizations should maintain documented manual-override and failsafe procedures for refrigeration control that do not depend on the compromised remote-access path, and should treat OT network segmentation as a business continuity investment, not solely a security control, given the direct link between this attack class and physical product/safety loss.
