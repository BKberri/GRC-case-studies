# Control Mapping
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass

### NIST AI RMF
| Function | Finding |
|---|---|
| GOVERN | No documented policy requiring isolated, least-privilege cloud credentials for self-hosted AI infrastructure components |
| MAP | AI infrastructure trust boundaries (cluster manager vs. cloud account) were not mapped as a distinct risk surface from the AI model itself |
| MEASURE | No detection mechanism flagged anomalous administrative API key creation |
| MANAGE | No incident-response runbook specific to AI-infrastructure authentication-bypass scenarios in evidence |

### ISO/IEC 42001:2023
| Clause | Finding |
|---|---|
| 6.1.2 | AI risk assessment did not evidently extend to the cluster-management control plane as an AI-system risk surface |
| 8.4 | AI system impact assessment should explicitly cover cloud-credential exposure as a consequence of AI-infrastructure compromise |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Authentication trust-boundary logic is spoofable via client-controlled input |
| PROTECT | PR.PS-04 | Least-privilege scoping of cloud credentials reachable by the AI cluster manager was not enforced |
| DETECT | DE.CM-01 | No anomaly detection for administrative API key creation |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| IA-2 | Identification and Authentication | Trust-boundary authentication bypassed via header manipulation |
| AC-6 | Least Privilege | Cloud credentials over-exposed to the cluster-manager process |
| AU-6 | Audit Record Review | No evidence of alerting on new administrative key creation |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 5 | Account Management | Persistent admin API keys created without secondary control |
| Control 4 | Secure Configuration | Reverse-proxy trust configuration permitted header-based spoofing |

### MITRE ATLAS / ATT&CK
| Technique | ID | Relevance |
|---|---|---|
| External Harms via ML Artifact Misuse | AML.T0048 | Malicious inference backend used as attack delivery mechanism |
| Exploit Public-Facing Application | T1190 | Initial access via authentication bypass |
| Create Account | T1136 | Persistent administrative API keys created |
| Unsecured Credentials | T1552 | Cloud credential theft from the cluster-manager process |
