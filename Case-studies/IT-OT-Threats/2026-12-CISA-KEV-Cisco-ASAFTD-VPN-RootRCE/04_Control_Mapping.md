# Control Mapping
## 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| IDENTIFY | ID.AM-02 | Asset inventories must track actual running firmware/software build level, not just "patched CVE" status, since this fix pre-dates its own CVE by three months |
| PROTECT | PR.PS-02 | Perimeter VPN infrastructure requires hardening-release tracking with the same urgency as advisory-linked security releases |
| DETECT | DE.CM-01 | VPN web-server request logs and device-reload events should be monitored for indicators consistent with crafted-HTTP-request exploitation |
| RESPOND | RS.MI-02 | No workaround exists; incident response plans must include a VPN-service-disable contingency for undeployable emergency patches |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| SI-2 | Flaw Remediation | Fix existed since September 2026; the gap is patch-prioritization process, not patch availability — hardening releases require the same tracking rigor as CVE-linked advisories |
| CM-6 | Configuration Settings | Organizations unable to patch within the federal deadline must document VPN-disable as a configuration-level compensating control |
| RA-5 | Vulnerability Monitoring and Scanning | Vulnerability scanning tooling should flag devices below the fixed-release threshold independent of whether a CVE/advisory existed at time of the underlying code change |
| SC-7 | Boundary Protection | Root-level compromise of perimeter VPN infrastructure defeats the boundary-protection function entirely; segmentation behind the firewall limits blast radius |
| IR-4 | Incident Handling | Devices confirmed vulnerable prior to November 2026 (when Cisco confirms exploitation began) warrant compromise investigation, not patch-and-close remediation |

### ISO/IEC 27001:2022
| Annex A Clause | Finding |
|---|---|
| A.8.8 | Management of technical vulnerabilities — process gap in distinguishing security-relevant "hardening" releases from routine maintenance |
| A.8.20 | Networks security — perimeter VPN infrastructure is the primary network boundary control; its compromise has cascading effect on every other network control |
| A.5.24 | Incident management planning — a no-workaround, root-RCE finding on internet-facing infrastructure requires a pre-defined emergency change-management path that bypasses standard patch-cadence review |

### CIS Controls v8
| Control | Safeguard | Finding / Remediation |
|---|---|---|
| Control 7 | 7.4 — Perform Automated Application Patch Management | Patch/migrate all ASA/FTD devices to the fixed-release versions listed in the Threat Intelligence report within the 3-day federal deadline |
| Control 4 | 4.1 — Establish and Maintain a Secure Configuration Process | Disable remote-access VPN on devices that cannot be patched immediately, as the only available compensating control |
| Control 13 | 13.1 — Centralize Security Event Alerting | Centralize VPN web-server and device-reload event logging to detect the crafted-HTTP-request exploitation pattern |
