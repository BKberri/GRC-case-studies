# Control Mapping
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.PS-01 | Persistent-cookie and certificate-validation session handling permitted root-level command execution |
| PROTECT | PR.AA-03 | Client certificate validation for clustered TLS sessions was insufficient |
| DETECT | DE.CM-01 | Monitoring for anomalous command execution on edge-facing collaboration infrastructure should be verified |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| IA-5 | Authenticator Management | Persistent session cookies functioned as a durable, improperly protected authenticator |
| SC-23 | Session Authenticity | Client-certificate validation for clustered sessions failed to establish session authenticity |
| SI-2 | Flaw Remediation | No workaround exists; upgrade to fixed release is the sole remediation |

### ISO/IEC 27001:2022
| Annex A Control | Finding |
|---|---|
| A.8.5 | Secure authentication for clustered session handling was not enforced |
| A.8.24 | Cryptographic/certificate validation controls for TLS-enabled clustering were insufficient |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 7 | Continuous Vulnerability Management | Zero-workaround critical CVE requires emergency patch deployment |
| Control 4 | Secure Configuration of Enterprise Assets and Software | Clustering/TLS configuration should be reviewed against Cisco's hardening guidance alongside this patch |
