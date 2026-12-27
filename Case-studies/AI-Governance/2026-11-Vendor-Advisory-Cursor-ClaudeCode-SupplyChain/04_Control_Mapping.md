# Control Mapping
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain

### NIST AI RMF
| Function | Finding |
|---|---|
| GOVERN | No evident governance requirement for independent integrity verification of AI-coding-tool marketplace extensions beyond marketplace-level trust |
| MAP | Fourth-party AI-infrastructure dependencies (Fireworks AI, in Cursor's supply chain) were not evidently mapped as a distinct risk surface by downstream AI-tooling consumers |
| MEASURE | No detection signal available to an end-user organization for a marketplace-distribution compromise occurring upstream of their own environment |
| MANAGE | Incident response for a trusted-marketplace malware-distribution event should be a defined scenario in the AI-tooling risk-management program |

### ISO/IEC 42001:2023
| Clause | Finding |
|---|---|
| 6.1.2 | AI tool-chain risk assessment should extend to marketplace/extension-distribution integrity, not only the AI model itself |
| 8.4 | AI system impact assessment did not evidently account for fourth-party-cascading compromise scenarios in the AI development tool-chain |

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.PS-02 | No independent signature/hash verification evidently applied to marketplace-distributed extensions before installation |
| DETECT | DE.CM-01 | Endpoint monitoring for unauthorized SSH key installation or persistence-mechanism changes should be verified across developer fleets |
| RESPOND | RS.MI-02 | Credential rotation required for any account or system with unresolved exposure status |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SR-3 | Supply Chain Controls and Processes | Fourth-party (Fireworks AI) credential exposure cascaded into a marketplace-distribution compromise with no intervening control |
| SI-7 | Software, Firmware, and Information Integrity | Marketplace extension integrity was not independently verifiable by end-user organizations beyond vendor-level trust |
| AC-6 | Least Privilege | Marketplace-publishing credentials, once compromised, carried disproportionate blast radius (direct content injection into a trusted distribution channel) |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 16 | Application Software Security | Developer-tool extension/package integrity verification requires strengthening organization-wide |
| Control 13 | Network Monitoring and Defense | Egress and endpoint monitoring for unauthorized SSH persistence mechanisms should be confirmed across developer endpoints |

### MITRE ATLAS / ATT&CK
| Technique | ID | Relevance |
|---|---|---|
| Supply Chain Compromise | T1195 | Fourth-party credential leak cascaded into marketplace-distribution compromise |
| Compromise Software Supply Chain | T1195.002 | Trojanized extension distributed through a trusted marketplace under another vendor's brand |
| Create or Modify System Process (SSH backdoor) | T1543 | Attempted persistent SSH backdoor installation on developer systems |
