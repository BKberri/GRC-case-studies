# Control Mapping
## 2026-12-CISA-Advisory-AgenticOffensiveFrameworks

### NIST AI Risk Management Framework (AI RMF)
| Function | Subcategory | Finding |
|---|---|---|
| MAP | MAP 5.1 | Organizations have not yet categorized "adversarial use of agentic AI tooling against our own environment" as a distinct threat-model input, despite CISA now treating it as a named category |
| MEASURE | MEASURE 2.11 | Few organizations have instrumented detection specifically for AI/agent-speed attack signatures (high-volume bursts, disabled tooling) as distinct from conventional intrusion indicators |
| GOVERN | GOVERN 1.5 | AI-enabled offensive capability against the organization is an emerging risk that board/CISO risk registers should explicitly track, not fold silently into generic "advanced threat actor" risk |

### MITRE ATLAS (AI/ML Threat TTPs)
| Tactic | Relevance | Finding |
|---|---|---|
| ML Attack Staging | AOFs represent attacker-side use of LLM/agentic automation to stage and sequence offensive actions at machine speed | No current detection content in most SOCs is tuned to agentic-tooling behavioral signatures |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Least-privilege enforcement for public-facing appliances and service principals is the advisory's top preventive recommendation and a recurring gap this program has logged across multiple incidents |
| DETECT | DE.CM-01 / DE.AE-02 | Detection must be re-tuned for high-volume, automated-intrusion bursts and disabled-security-tool events consistent with AOF-enabled compromise |
| RESPOND | RS.MI-01 | Incident response plans require pre-authorized, pre-tested containment actions to keep pace with machine-speed incidents |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| AC-6 | Least Privilege | Advisory explicitly calls for least-privilege scoping of public-facing appliances and service principals |
| IA-2 | Identification and Authentication | Phishing-resistant MFA and elimination of legacy authentication methods is an explicit advisory recommendation |
| AU-6 | Audit Record Review, Analysis, and Reporting | Centralized, protected SIEM logging is required to detect AOF-speed automated activity |
| IR-4 | Incident Handling | IR plans must be developed and rehearsed specifically for AOF-enabled scenarios |
| SC-7 | Boundary Protection | Network segmentation limits blast radius when automated intrusion compromises one segment |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.5.15 | Access control policy should explicitly address service-principal and API-key least privilege given AOF targeting of these paths |
| A.8.16 | Monitoring activities require tuning for automated, high-speed intrusion patterns distinct from conventional baselines |
| A.5.24 | Incident management planning should incorporate AOF-specific scenarios per the joint advisory's guidance |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 6 | Access Control Management | Least-privilege enforcement for service accounts/principals is the primary preventive control named in the advisory |
| Control 8 | Audit Log Management | Centralized log collection to a protected SIEM is required to detect automated intrusion bursts |
| Control 17 | Incident Response Management | IR playbooks must be developed and exercised for AOF-enabled incident scenarios |
