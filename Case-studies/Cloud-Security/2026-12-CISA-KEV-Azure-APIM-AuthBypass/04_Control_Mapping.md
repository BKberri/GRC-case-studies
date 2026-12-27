# Control Mapping
## 2026-12-CISA-KEV-Azure-APIM-AuthBypass

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Authorization checks on administrative and secrets-management operations failed to verify caller identity/permissions correctly |
| PROTECT | PR.DS-01 | Secrets managed through the API governance layer require protection equivalent to a dedicated secrets manager, not just routing-layer treatment |
| RESPOND | RS.MI-02 | Credential rotation and downstream-system investigation are required mitigations beyond the vendor's own patch |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| AC-3 | Access Enforcement | Incorrect authorization allowed administrative operations without proper permission verification |
| IA-5 | Authenticator Management | Affected credentials/secrets require rotation per vendor guidance given confirmed unauthorized access to secrets-management functions |
| SI-4 | System Monitoring | Downstream systems reachable via affected credentials require investigation for unexpected activity |
| SC-7 | Boundary Protection | API management control-plane access should be scoped and monitored as a high-value target, not treated as routing infrastructure alone |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.3 | Information access restriction — the flaw bypassed intended access restrictions on administrative functions |
| A.8.24 | Use of cryptography/secrets management — secrets brokered through APIM require protection and rotation procedures consistent with a secrets-management system |
| A.5.24 | Incident management — credential rotation and downstream investigation should be a defined incident-response procedure for API-gateway-layer incidents |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 3 | Data Protection | Secrets and credentials brokered through API management require data-protection controls equivalent to a dedicated vault |
| Control 6 | Access Control Management | Administrative access to API management control planes should be reviewed and restricted to least privilege |
| Control 7 | Continuous Vulnerability Management | KEV-listed critical CVE requires expedited remediation within the CISA-mandated window |
