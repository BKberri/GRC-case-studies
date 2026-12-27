# Control Mapping
## 2026-12-CISA-KEV-Rejetto-HFS-AuthBypass

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.RA-01 | Third-party/open-source file-sharing software should be included in vulnerability and cryptographic-design review, not only mainstream enterprise platforms |
| PROTECT | PR.PS-04 | Session-token generation must use a cryptographically secure random number generator; `Math.random()` is unsuitable for security-critical tokens |
| DETECT | DE.CM-01 | Network monitoring should flag internet-exposed file-sharing infrastructure and anomalous outbound relay-style traffic |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SC-13 | Cryptographic Protection | Session-cookie signing relied on a non-cryptographic PRNG, violating cryptographic-strength requirements for authentication tokens |
| IA-2 | Identification and Authentication | Forged session cookies defeat the authentication mechanism entirely for an unauthenticated remote attacker |
| SI-2 | Flaw Remediation | Vendor patch (3.2.1) is available; BOD 26-04 sets the FCEB remediation deadline |
| IR-4 | Incident Handling | Forensic triage requirement under BOD 26-04 necessitates pre-built collection procedures for this asset class |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.24 | Use of cryptography — the underlying flaw is a cryptographic design weakness in session-token generation |
| A.8.9 | Configuration management should restrict internet exposure of file-sharing infrastructure pending patch |
| A.5.24 | Incident management planning should include forensic triage procedures for compromised self-hosted file servers |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 7 | Continuous Vulnerability Management | KEV-listed critical CVE requires expedited patch deployment within the CISA-mandated window |
| Control 12 | Network Infrastructure Management | Internet exposure of file-sharing servers should be restricted or firewalled pending patch |
| Control 13 | Network Monitoring and Defense | Outbound traffic from file-sharing hosts should be monitored for relay/pivot activity consistent with the GT13 pattern |
