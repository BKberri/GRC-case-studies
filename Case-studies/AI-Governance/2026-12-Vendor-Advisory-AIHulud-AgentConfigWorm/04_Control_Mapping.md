# Control Mapping
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm

### NIST AI RMF
| Function | Category | Finding |
|---|---|---|
| GOVERN | GOVERN 1.1 | Organizations need an explicit policy treating AI-agent configuration files as an untrusted supply-chain input requiring review, not an implicitly-trusted project setting |
| MAP | MAP 1.5 | AI-agent deployment risk mapping must include the agent's own configuration-ingestion behavior as an attack surface, not only the AI model/platform itself |
| MANAGE | MANAGE 2.3 | Incident response processes must extend to AI-agent-specific supply-chain compromise, including credential rotation scoped to AI-agent-accessible repositories |

### ISO/IEC 42001:2023
| Clause | Finding |
|---|---|
| 6.1.2 | AI risk assessment — this incident demonstrates a risk class (agent auto-configuration trust abuse) not covered by traditional AI-model risk assessment, which typically focuses on model behavior rather than agent tooling supply chain |
| 8.4 | AI system impact assessment — organizations deploying AI coding agents should assess the blast radius of a compromised developer credential propagating through agent-readable repositories |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.SC-04 | Supply-chain risk assessment should explicitly cover AI-agent configuration files as a software-supply-chain component |
| PROTECT | PR.PS-01 | Configuration management baselines should extend to AI-agent rules/hooks/MCP definitions, with change review equivalent to code review |
| DETECT | DE.CM-07 | Monitoring for unauthorized changes to AI-agent configuration files across repositories |

### CIS Controls v8
| Control | Safeguard | Finding / Remediation |
|---|---|---|
| Control 16 | 16.1 — Establish and Maintain a Secure Application Development Process | Extend secure-development process requirements to AI-agent configuration files as a reviewable artifact |
| Control 6 | 6.8 — Define and Maintain Role-Based Access Control | Scope which repositories and credentials a given developer's AI-agent sessions can reach, limiting propagation blast radius |
| Control 3 | 3.3 — Configure Data Access Control Lists | Credential and token scoping to minimize the reach of any single compromised developer account |
