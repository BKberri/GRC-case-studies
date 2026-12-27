# Control Mapping
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.RA-01 | Organizations must inventory all on-premises Exchange servers and build levels to determine mitigation eligibility (EM Service vs. EOMT) |
| PROTECT | PR.PS-04 | No vendor patch exists; interim mitigation (EM Service/EOMT) is the only available protective control |
| DETECT | DE.CM-01 | OWA session and mail-send activity should be monitored for anomalous read/send patterns consistent with session hijacking |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-2 | Flaw Remediation | No permanent flaw remediation (patch) is available; organizations must document and track the interim-mitigation posture as a compensating control |
| IA-2 | Identification and Authentication | Session-level compromise bypasses normal authentication controls by riding an already-authenticated OWA session |
| SI-4 | System Monitoring | Mail-send and OWA access logs require monitoring for indicators consistent with this CVE's exploitation pattern |
| AT-2 | Literacy Training and Awareness | User awareness of the crafted-email vector is a relevant compensating control given the user-interaction-dependent exploitation path |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.26 | Application security requirements — OWA's handling of email content requires stronger input sanitization than currently implemented, pending the vendor fix |
| A.8.16 | Monitoring activities — mailbox and session-level monitoring should be tuned to detect indicators of this exploitation pattern |
| A.5.24 | Incident management — organizations should have a defined procedure for responding to confirmed or suspected OWA session compromise |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 7 | Continuous Vulnerability Management | KEV-listed critical CVE with an elapsed federal remediation deadline requires expedited mitigation tracking even absent a patch |
| Control 9 | Email and Web Browser Protections | Email filtering and browser-session protections are directly relevant compensating controls for this vector |
| Control 17 | Incident Response Management | Response procedures should specifically address OWA session hijacking indicators given the active-exploitation status |
