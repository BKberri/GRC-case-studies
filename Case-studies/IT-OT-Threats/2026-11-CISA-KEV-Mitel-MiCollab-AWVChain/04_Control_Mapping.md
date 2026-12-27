# Control Mapping: Mitel MiCollab AWV Component — Five-CVE Chain

## NIST CSF 2.0

| Function | Category | Subcategory | Application |
|---|---|---|---|
| Identify | Risk Assessment (ID.RA) | ID.RA-1 | Document AWV component version and exposure across all MiCollab deployments |
| Identify | Asset Management (ID.AM) | ID.AM-2 | Inventory internet-facing AWV conferencing endpoints specifically, as distinct from internal-only MiCollab functions |
| Protect | Platform Security (PR.PS) | PR.PS-2 | Apply Mitel's 10.3.0.18 patch per KB000129195; disable AWV external exposure where patching is delayed |
| Detect | Continuous Monitoring (DE.CM) | DE.CM-1 | Monitor AWV component logs for anomalous file uploads, XML payloads, or command-execution indicators |
| Respond | Mitigation (RS.MI) | RS.MI-3 | Track remediation against BOD 26-04 due dates (2026-11-28 / 2026-12-09) |

## NIST SP 800-53 Rev 5

- **RA-5 (Vulnerability Monitoring and Scanning):** Scan MiCollab deployments for affected version strings; this chain will not be reliably detected by generic web-vulnerability scanners without vendor-specific signatures.
- **SI-2 (Flaw Remediation):** Apply vendor patch within organizational SLA aligned to BOD 26-04 timelines for federal and federally-adjacent entities.
- **SI-10 (Information Input Validation):** Root-cause control for the XML injection (CVE-2026-133303), command injection (CVE-2026-133323), and file-upload (CVE-2026-133275) weaknesses — all stem from insufficient input/parameter validation in the AWV component.
- **AC-3 (Access Enforcement) / IA-2 (Identification and Authentication):** Relevant to the weak-authentication (CVE-2026-133311) and fail-open (CVE-2026-133324) entries.
- **SC-7 (Boundary Protection):** Supports the interim mitigation of restricting external access to the AWV component pending patch deployment.

## ISO/IEC 27001:2022

- **A.8.8 (Management of Technical Vulnerabilities):** Direct applicability — timely identification and remediation of the MISA-2026-0012 advisory.
- **A.8.26 (Application Security Requirements):** Input validation requirements for conferencing/web components exposed externally.
- **A.5.30 (ICT Readiness for Business Continuity):** Relevant given UC platform criticality to organizational communications continuity.

## CIS Controls v8

- **7.1 / 7.5 (Vulnerability Management):** Establish and maintain a vulnerability management process covering vendor UC appliances, not just general-purpose IT assets.
- **16.11 (Leverage Vetted Modules or Services for Application Security Components):** Applicable to the AWV component's handling of untrusted input.
- **12.2 (Establish and Maintain a Secure Network Architecture):** Supports segmentation of AWV conferencing functionality from core PBX/directory trust zones.
