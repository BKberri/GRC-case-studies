# Control Mapping
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.AM-02 | Internet-facing IIS asset inventory (2M+ hosts industry-wide per VulnCheck) is frequently incomplete; organizations must confirm full coverage including WSUS |
| PROTECT | PR.PS-04 | December 2026 Patch Tuesday remediation must be deployed to every IIS instance, including those not using a modern TargetFramework setting |
| DETECT | DE.CM-01 | Web server and IIS worker-process logs require review for exploitation indicators predating patch deployment |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-2 | Flaw Remediation | Vendor patch available (December 2026 Patch Tuesday); deployment to all instances, including WSUS, is the primary remediation |
| RA-5 | Vulnerability Monitoring and Scanning | Internet-facing IIS infrastructure requires active scanning to confirm patch status given confirmed mass exploitation |
| SC-7 | Boundary Protection | WAF rules (e.g., the Azure WAF custom rule) serve as a compensating control during the patch-deployment window |
| SI-4 | System Monitoring | Logging and monitoring for anomalous process execution from IIS worker processes is a key detective control |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.8 | Management of technical vulnerabilities — rapid patch deployment is required given confirmed mass exploitation within 24 hours of disclosure |
| A.8.9 | Configuration management — legacy applications lacking a modern TargetFramework configuration represent a standing configuration gap |
| A.8.16 | Monitoring activities — detection tuning for this exploitation pattern should be incorporated into standing web-server monitoring |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 1 | Inventory and Control of Enterprise Assets | Complete internet-facing IIS asset inventory, including WSUS, is a precondition for confirming remediation coverage |
| Control 7 | Continuous Vulnerability Management | KEV-listed critical CVE with an elapsed federal remediation deadline requires expedited patch deployment tracking |
| Control 13 | Network Monitoring and Defense | WAF and network-layer detection rules provide compensating coverage during the patch-deployment window |
