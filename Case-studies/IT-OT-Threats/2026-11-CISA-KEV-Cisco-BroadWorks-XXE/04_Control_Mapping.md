# Control Mapping
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| GOVERN | GV.SC-07 | Third-party/tenant risk from shared telecom infrastructure was not visibly assessed for cascading credential-compromise exposure |
| IDENTIFY | ID.RA-01 | Vulnerability in a default parser configuration (external entity resolution enabled) was not identified prior to active exploitation |
| PROTECT | PR.PS-01 | Secure configuration baseline for the OCI XML Parser did not disable external entity resolution |
| PROTECT | PR.AA-05 | Provisioning interface lacked adequate network access restriction (unauthenticated directory listing per Malbear) |
| DETECT | DE.CM-01 | No evidence exploitation was detected internally before third-party (Malbear Labs) and CISA KEV disclosure |
| RESPOND | RS.MI-02 | Credential rotation scope spans the operator and 13 downstream tenants, requiring a coordinated multi-party response plan |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-10 | Information Input Validation | OCI XML Parser did not reject/neutralize external entity references |
| SC-28 | Protection of Information at Rest | System identity private key accessible to the exploited process |
| IA-5 | Authenticator Management | Recovered SSL credential sets indicate inadequate isolation of authenticator material from application-layer exposure |
| AC-4 | Information Flow Enforcement | Provisioning interface exposure (unauthenticated directory listing) indicates missing flow/access enforcement at the network boundary |
| SI-4 | System Monitoring | No internal detection of active exploitation prior to external disclosure |

### ISO/IEC 27001:2022 Annex A
| Clause | Control | Finding |
|---|---|---|
| A.8.26 | Application security requirements | Secure-by-default XML parsing was not enforced |
| A.8.24 | Use of cryptography | Private key / SSL credential protection was insufficient against an application-layer disclosure path |
| A.8.9 | Configuration management | Default-enabled external entity resolution is a configuration-management failure |
| A.5.23 | Information security for use of cloud services | Downstream-tenant cloud/data-center dependency on the compromised operator's credentials was not isolated |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 4 | Secure Configuration of Enterprise Assets and Software | Parser default (external entity resolution enabled) is an insecure default that should have been hardened |
| Control 3 | Data Protection | Private key and credential material were not adequately isolated from the vulnerable process |
| Control 13 | Network Monitoring and Defense | Active exploitation was not detected via network monitoring before external parties surfaced it |

### MITRE ATT&CK
| Technique | ID | Relevance |
|---|---|---|
| Exploit Public-Facing Application | T1190 | Initial access via the OCI-P provisioning interface |
| Unsecured Credentials: Credentials In Files | T1552.001 | Private key and SSL credential sets recovered from the host |
| Obtain Capabilities: Tool | T1588.002 | Jailbroken DeepSeek Flash model used to automate exploitation (per Malbear Labs) |
