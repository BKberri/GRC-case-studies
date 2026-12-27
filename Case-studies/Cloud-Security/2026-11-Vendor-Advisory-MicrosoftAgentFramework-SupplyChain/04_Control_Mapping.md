# Control Mapping
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain

### NIST AI RMF
| Function | Finding |
|---|---|
| GOVERN | No evident organizational policy requiring hash-pinning or SBOM verification specifically for AI-agent tooling dependencies, as distinct from general software dependencies |
| MAP | AI-agent developer environments were not mapped as holding disproportionately broad cloud/CI credential access relative to typical application code |
| MEASURE | No detection signal existed for anomalous `.pth`-based startup execution introduced by a dependency update |
| MANAGE | Incident response for AI-tooling supply-chain compromise should be a defined runbook, not an ad hoc response |

### ISO/IEC 42001:2023
| Clause | Finding |
|---|---|
| 6.1.2 | AI risk assessment should explicitly extend to the AI-tooling software supply chain, not only the AI model/system itself |
| 8.4 | AI system impact assessment did not evidently account for credential-theft blast radius from a compromised agent-orchestration dependency |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.PS-02 | Software/dependency integrity verification (hash pinning) was not evidently enforced before this incident |
| DETECT | DE.CM-01 | No detection of anomalous startup-time code execution from an updated dependency |
| RESPOND | RS.MI-02 | Credential rotation and environment rebuild required following confirmed exposure |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SR-3 | Supply Chain Controls and Processes | First-party package publishing pipeline was compromised; downstream consumers had no independent verification layer |
| SI-7 | Software, Firmware, and Information Integrity | No package-integrity verification (hash/signature check) evidently enforced at install time |
| AC-6 | Least Privilege | CI/CD and developer environments held broad credential access reachable by a compromised dependency |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 16 | Application Software Security | Dependency pinning and SBOM practices for AI-agent tooling require strengthening |
| Control 6 | Access Control Management | CI/CD OIDC token scoping should be reviewed to limit blast radius of a single compromised dependency |

### MITRE ATLAS / ATT&CK
| Technique | ID | Relevance |
|---|---|---|
| Supply Chain Compromise | T1195 | Attacker compromised a first-party AI-tooling package's publishing pipeline |
| Unsecured Credentials | T1552 | Credential stealer harvested secrets from environment variables and configuration files |
| Steal Application Access Token | T1528 | Malware targeted Azure managed-identity and OIDC tokens specifically |
