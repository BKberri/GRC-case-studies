# POA&M / Remediation Plan, CVE-2026-109618 & CVE-2026-109619 (PHP Core RCE, "PHP2Shell")

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE

| # | Weakness | Action | Resource | Milestone / Due Date | Status |
|---|---|---|---|---|---|
| 1 | Unauthenticated RCE via out-of-memory cleanup logic reading stale request memory (CVE-2026-109618) | Upgrade all affected PHP installations to 8.5.12, 8.4.27, 8.3.36, or 8.2.35 | Application/Platform Engineering team | Within 24 hours | Open, Emergency |
| 2 | Unauthenticated RCE via stale worker-process state reuse across requests (CVE-2026-109619) | Covered by the same version upgrade as Item 1; confirm the fix applies across all deployment models (e.g., worker-pool configurations) in use | Application/Platform Engineering team | Within 24 hours | Open, Emergency |
| 3 | End-of-life PHP branches (7.3.0 and earlier) with no official fix | Inventory any systems still running PHP 7.3.0 or earlier; apply an available unofficial distro/vendor backport as an interim measure and prioritize migration to a supported PHP version | IT Asset Management / Application Engineering | Interim mitigation within 5 business days; migration plan within 30 days | Open |
| 4 | Unverified exploitation history given attempts observed 2026-10-17, four days before patch availability | Review logs on all internet-facing PHP hosts for activity consistent with reported exploitation-attempt telemetry covering the period from 2026-10-17 forward | SOC / Incident Response team | Within 72 hours | Open |
| 5 | Not yet KEV-listed despite confirmed exploitation-attempt telemetry and agency urging (CISA, FBI, NSA, NCSC) | Monitor the CISA KEV catalog for formal listing and treat the current Critical rating as independent of KEV status pending any update | GRC / Vulnerability Management team | Ongoing, review weekly | Open |
| 6 | Dual-use AI vulnerability-discovery capability demonstrated by this case | Log this case in the AI governance program's risk register as a MAP/MANAGE-function reference point for dual-use offensive AI capability, per NIST AI RMF and ISO/IEC 42001 | AI Governance / GRC team | Within 30 days | Open |

**Specific Patch/Configuration Reference:** PHP security releases 8.5.12, 8.4.27, 8.3.36, and 8.2.35, published 2026-10-21 at 14:00 UTC.

**Owner of Record:** Blaise Kingko (Program POA&M Owner) | **Last Updated:** 2026-10-23
