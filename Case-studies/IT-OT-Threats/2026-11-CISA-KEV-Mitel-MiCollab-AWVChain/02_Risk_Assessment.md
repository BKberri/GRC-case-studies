# Risk Assessment: Mitel MiCollab AWV Component — Five-CVE Chain

## Risk Statement

Mitel MiCollab deployments running AWV on version 10.3.0.18 or earlier are exposed to a chainable, unauthenticated exploitation path culminating in arbitrary OS command execution (CVSS 10.0), with CISA-confirmed active exploitation and a BOD 26-04 forensic-triage obligation on three of five constituent CVEs.

## Likelihood Assessment: 5 (Very High)

- All five CVEs added to CISA KEV on 2026-11-25 — confirmed active exploitation in the wild.
- No authentication or user interaction required for any CVE in the chain.
- Network attack vector (AV:N) across all five.
- CISA assigned BOD 26-04 forensic-triage status to three entries, reflecting its own assessment of active/ongoing exploitation risk.
- Vendor's own advisory confirms the CVEs are designed to be chained, lowering the skill/effort bar for a complete compromise once any one entry point is found exposed.
- Mitel UC products have a precedent of real-world exploitation (CVE-2024-41713 / CVE-2024-55550, KEV-added January 2025), indicating threat actors already monitor this vendor's advisories for exploitable disclosures.

## Impact Assessment: 5 (Very High)

- Full chain yields unauthenticated, network-exploitable OS command execution (CVSS 10.0) — complete loss of confidentiality, integrity, and availability on the affected host.
- AWV/MiCollab systems commonly sit at a trust boundary with PBX, SIP trunking, directory, and presence infrastructure; compromise is a credible pivot point into the broader communications estate.
- Internet-facing AWV conferencing functionality is a common and often intentional deployment pattern, increasing realistic exposure versus an internal-only service.
- Business communications outage or interception carries both operational continuity and confidentiality consequences (call content, directory data, conferencing credentials).

## Overall Risk Score: 25 — Critical

Likelihood (5) × Impact (5) = 25. Placed in the Critical band (20–25) consistent with the register's established scoring methodology and with how the GT13/Check Point SmartConsole and FinCEN federal-breach-cluster cases were scored this same reporting period.

## Framework Mapping (Risk Lens)

- **NIST CSF 2.0:** ID.RA-1 (vulnerabilities identified and documented), RS.MI-3 (newly identified vulnerabilities mitigated or documented as accepted risk)
- **NIST SP 800-53 Rev 5:** RA-5 (Vulnerability Monitoring and Scanning), SI-2 (Flaw Remediation), SI-10 (Information Input Validation — root cause for CWE-91/CWE-78/CWE-434)
- **CIS Controls v8:** Control 7 (Continuous Vulnerability Management), Control 16.11 (Leverage Vetted Modules/Services for Application Security — relevant to input-validation failures across the chain)

## Compensating Controls Considered

Organizations unable to patch immediately can restrict external access to the AWV component per Mitel's published mitigation. This reduces but does not eliminate risk for deployments where AWV conferencing must remain externally reachable for business purposes (external participant dial-in, partner conferencing) — in those cases, patching remains the only complete remediation.
