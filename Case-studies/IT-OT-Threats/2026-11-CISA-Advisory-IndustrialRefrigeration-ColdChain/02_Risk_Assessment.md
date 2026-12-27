# Risk Assessment
## 2026-11-CISA-Advisory-IndustrialRefrigeration-ColdChain

## Risk Scoring
| Method | Score | Rating |
|---|---|---|
| Likelihood x Impact Matrix | 4 x 5 = 20 | Critical |
| Qualitative Severity | Advisory-confirmed active multi-country campaign against safety-relevant OT | Critical |
| FAIR Qualitative | High loss exposure - potential for physical/product loss (spoilage), safety hazard (refrigerant), and food/pharma regulatory exposure | Critical |

## Risk Narrative
Likelihood is scored at 4 (confirmed active campaign, not theoretical) based on the joint CISA/FBI advisory's confirmation of multi-country victims and an identified, repeatable attack pattern (weak remote-access credentials plus flat OT networks). Impact is scored at 5 because the consequence class is physical and safety-relevant, not purely informational: manipulated refrigeration setpoints can spoil food or pharmaceutical cold-chain products (triggering regulatory and financial loss) and, in ammonia or other hazardous-refrigerant systems, create a genuine safety hazard. The combination of a confirmed active campaign and physical/safety consequence drives the Critical rating.

## Framework Control Gaps
- **IEC 62443 Zone/Conduit Segmentation:** The advisory's core finding is that many victim environments lack adequate IT/OT network segmentation, allowing an IT-style credential compromise to directly reach OT control functions.
- **NIST 800-53 IA-5 (Authenticator Management):** Weak, default, or reused credentials on OT remote-access services is the confirmed initial-access vector.
- **NIST 800-53 SC-7 (Boundary Protection):** Absent or incomplete network boundary controls between remote-access entry points and OT control planes.
- **NIST CSF 2.0 DE.CM-01:** Many victim organizations appear to have lacked monitoring sufficient to detect anomalous setpoint changes before physical consequences occurred.

## Residual Risk Statement
Residual risk remains Medium-High even after credential hardening and MFA enforcement, because the underlying root cause - insufficient IT/OT network segmentation - requires a longer-term architectural remediation (zone/conduit design per IEC 62443) rather than a single control fix. Organizations should treat segmentation remediation as the primary driver of sustained risk reduction, with credential hardening as the immediate interim control.
