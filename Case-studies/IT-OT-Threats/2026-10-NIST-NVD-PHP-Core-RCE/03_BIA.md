# Business Impact Analysis, CVE-2026-109618 & CVE-2026-109619 (PHP Core RCE, "PHP2Shell")

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE | **Scope:** Illustrative organization operating one or more PHP-based web applications or PHP-based platforms (e.g., WordPress) in production

## 1. Affected Business Function

Any public-facing web application, API, or content-management platform built on PHP, including WordPress and other PHP-based platforms, spanning e-commerce, customer portals, internal web tooling, and content delivery, wherever PHP handles untrusted inbound requests.

## 2. Impact Categories

| Category | Impact if Exploited |
|---|---|
| **Confidentiality** | Unauthenticated RCE enables full read access to application data, configuration, and credentials stored on or reachable from the compromised host |
| **Integrity** | Attacker-controlled code execution enables arbitrary modification of application logic, content, and stored data |
| **Availability** | RCE can be used to disrupt or take down the affected web application or its underlying host |
| **Regulatory** | A confirmed compromise of a PHP-based application handling regulated data (e.g., customer PII, payment data) may trigger breach-notification obligations depending on data scope and jurisdiction |
| **Reputational** | PHP's footprint across roughly 70% of the internet (per Wiz Research's estimate), including WordPress and other widely used platforms, means a publicized compromise of unpatched, internet-facing infrastructure reads as a basic patch-hygiene failure to customers and auditors |

## 3. Recovery Time / Point Objectives (Illustrative)

- **RTO:** 2–6 hours to upgrade affected PHP installations to 8.5.12, 8.4.27, 8.3.36, or 8.2.35 across a standard web fleet; longer for organizations running end-of-life PHP branches that require a version migration rather than a point upgrade.
- **RPO:** Not directly applicable to an RCE vulnerability itself; any host confirmed compromised must be evaluated under incident-response data-integrity assumptions rather than a backup-based recovery point.

## 4. Dependency Mapping

PHP is a runtime dependency underlying the application layer itself, not a discrete service that can be isolated or failed over independently; every application, plugin, and CMS instance running on an affected PHP version inherits the exposure, including third-party and vendor-managed PHP-based platforms an organization may not directly control.

## 5. Criticality Determination

**Critical** for any organization running an affected PHP version on an internet-facing host, and **maximum criticality** for organizations still running PHP 7.3.0 or earlier end-of-life branches, which have no official fix from the PHP project and require a migration rather than a patch.
