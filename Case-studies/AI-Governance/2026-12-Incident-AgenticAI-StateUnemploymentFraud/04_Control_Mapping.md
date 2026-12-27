# Control Mapping
## 2026-12-Incident-AgenticAI-StateUnemploymentFraud

### NIST AI Risk Management Framework
| Function | Category | Finding |
|---|---|---|
| MAP | MAP 5.1 | Dual-use AI tooling (Artex) was released for a legitimate testing purpose without sufficient controls against repurposing for real-world attacks |
| MEASURE | MEASURE 2.11 | Organizations lack established baselines for distinguishing machine-speed automated abuse from human-paced fraud patterns in claims/account-update workflows |
| MANAGE | MANAGE 4.1 | Incident response plans should explicitly account for agentic-AI-accelerated attack timelines, consistent with this program's RR-177 recommendation |

### MITRE ATLAS
| Tactic | Finding |
|---|---|
| Reconnaissance | Automated agentic tooling can rapidly profile a target organization's claim-filing and account-update workflows |
| ML Attack Staging | Agent-orchestrated tooling (Artex and comparable platforms) automates the staging of high-volume, machine-speed exploitation attempts |
| Impact | Successful exploitation directly manipulates payment-redirect data, the attacker's ultimate objective in this incident class |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Post-filing account/banking-detail changes require stronger step-up authentication than apparently existed in the affected portals |
| DETECT | DE.CM-01 | Detection thresholds should be recalibrated for machine-speed, high-volume automated attack bursts |
| RESPOND | RS.MI-01 | Taking portals offline was an effective, if costly, incident-containment action several states used |

### ISO/IEC 42001:2023
| Clause | Finding |
|---|---|
| 6.1.2 (AI risk assessment) | Dual-use AI-agent platforms should be assessed for weaponization/repurposing risk before or at public release |
| 8.4 (AI system impact assessment) | Downstream misuse of a publicly released AI agent platform illustrates the need for ongoing impact assessment beyond initial release |
