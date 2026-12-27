# Control Mapping
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.AM-02 | Asset inventories must capture HTTP/2 and HTTP/3 enablement status on IIS servers, since HTTP/1.1-only servers are confirmed unaffected |
| PROTECT | PR.PS-04 | Patch deployment alone is insufficient protection; machine-key rotation is a required compensating protective action |
| PROTECT | PR.AA-03 | Compromised cryptographic material (machine keys) must be treated as a credential-management event requiring rotation, not merely a patchable defect |
| DETECT | DE.CM-01 | Multipart range requests over HTTP/2/HTTP/3 and ViewState deserialization errors should be monitored as exploitation indicators |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-2 | Flaw Remediation | Patch available since 2026-12-08; verify correct KB per edition/architecture rather than assuming generic "December patches" coverage |
| SC-12 | Cryptographic Key Establishment and Management | ASP.NET machine keys exposed prior to patching require mandatory rotation — patching does not invalidate already-disclosed keys |
| SC-28 | Protection of Information at Rest | web.config secrets (connection strings, API keys) disclosed alongside machine keys require full secret rotation, not key rotation alone |
| SI-4 | System Monitoring | IIS and application logs require monitoring for the documented exploit chain's indicators |
| CA-7 | Continuous Monitoring | Chain-impact scoring (9.8 independent vs. 7.5 vendor) should inform continuous risk-scoring processes rather than relying on vendor CVSS alone |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.24 | Use of cryptography — key-rotation procedures must cover scenarios where key material is disclosed via an information-disclosure vulnerability, not only via direct key-store compromise |
| A.8.8 | Management of technical vulnerabilities — vendor severity ratings require independent chain-impact validation before being used as the sole patch-prioritization input |
| A.8.16 | Monitoring activities — HTTP/2/HTTP/3 traffic patterns require monitoring coverage equivalent to HTTP/1.1, given this flaw's protocol-specific scope |

### CIS Controls v8
| Control | Safeguard | Finding / Remediation |
|---|---|---|
| Control 7 | 7.4 — Perform Automated Application Patch Management | Deploy the correct per-edition KB to every IIS-hosting Windows system |
| Control 16 | 16.11 — Leverage Vetted Modules or Services for Application Security Components | ViewState/machine-key cryptographic handling should be reviewed for defense-in-depth beyond relying on key secrecy alone |
| Control 3 | 3.11 — Encrypt Sensitive Data at Rest | web.config secrets should be migrated to a managed secret store where feasible, reducing the blast radius of a future similar disclosure flaw |
