# Control Mapping, CVE-2026-109618 & CVE-2026-109619 (PHP Core RCE, "PHP2Shell")

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE

## NIST CSF 2.0

| Function | Subcategory | Application |
|---|---|---|
| PROTECT | PR.PS-02, Software is maintained, replaced, and patched | Upgrade all PHP installations to 8.5.12, 8.4.27, 8.3.36, or 8.2.35 |
| DETECT | DE.CM-01, Networks and network services are monitored | Review logs for activity consistent with reported exploitation-attempt telemetry from 2026-10-17 forward |
| IDENTIFY | ID.RA-01, Vulnerabilities in assets are identified and documented | Maintain inventory of PHP versions in use, including end-of-life branches, to determine exposure scope |

## NIST SP 800-53 Rev 5

| Control | Title | Application |
|---|---|---|
| SI-2 | Flaw Remediation | Apply the vendor patch immediately across all affected PHP installations |
| SI-16 | Memory Protection | Root cause for both CVEs is uninitialized/stale memory handling within PHP core |
| CM-8 | System Component Inventory | Track PHP versions in use across the environment, including any end-of-life branches |

## ISO/IEC 27001:2022 Annex A

| Control | Title | Application |
|---|---|---|
| A.8.8 | Management of Technical Vulnerabilities | Vulnerability identified via vendor/researcher disclosure; tracked to remediation |
| A.8.9 | Configuration Management | Maintain accurate PHP runtime version inventory to determine affected systems |
| A.5.7 | Threat Intelligence | Incorporate exploitation-attempt telemetry (Amazon) into ongoing monitoring |

## CIS Controls v8

| Control | Safeguard | Application |
|---|---|---|
| Control 7 | 7.4, Vulnerability Remediation Process | Patch deployment across all affected PHP installations |
| Control 2 | 2.1, Establish and Maintain a Software Inventory | Identify every PHP version in use, including end-of-life branches |
| Control 4 | 4.1, Establish and Maintain a Secure Configuration Process | Standardize patch-current PHP baselines across managed hosts |

## Governance Note

NIST AI RMF (AI 100-1, MAP and MANAGE functions) and ISO/IEC 42001:2023 are discussed in the Threat Intelligence and Executive Summary artifacts in this bundle as a cross-cutting AI-governance lens on this case's AI-assisted discovery method. They are not mapped as technical control frameworks here because they do not govern the vulnerability itself; rather, they inform how an AI governance program should log and respond to AI's demonstrated role in offensive vulnerability discovery.
