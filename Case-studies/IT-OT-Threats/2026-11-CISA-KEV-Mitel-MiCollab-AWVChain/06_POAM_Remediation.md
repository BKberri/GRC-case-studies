# Plan of Action and Milestones (POA&M): Mitel MiCollab AWV Component — Five-CVE Chain

## POA-202611-008: Inventory and Version Confirmation

- **Weakness:** Unknown exposure — affected MiCollab/AWV deployments not yet confirmed against the vulnerable version range (10.3.0.18 and earlier).
- **Risk Rating:** Critical (25)
- **Milestone 1:** Inventory all MiCollab deployments and confirm installed version against the 10.3.0.18 threshold. Target: within 2 business days of this report.
- **Milestone 2:** Identify which deployments expose the AWV component externally (conferencing/dial-in use cases).
- **Resources Required:** IT operations / telephony administration team access to MiCollab management console.
- **Status:** Open

## POA-202611-009: Patch Deployment

- **Weakness:** CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323, CVE-2026-133324 (Mitel MISA-2026-0012)
- **Risk Rating:** Critical (25)
- **Milestone 1:** Apply Mitel's patch per KB000129195 to all affected MiCollab 10.3 deployments, or upgrade to a later unaffected release.
- **Milestone 2:** Validate patch application via version/build confirmation post-deployment.
- **Target Completion:** 2026-11-28 for the three BOD 26-04 forensic-triage-flagged CVEs (CVE-2026-133275, CVE-2026-133303, CVE-2026-133323); 2026-12-09 for the remaining two (CVE-2026-133311, CVE-2026-133324).
- **Resources Required:** Change-management window for MiCollab maintenance; telephony/UC administration team.
- **Status:** Open

## POA-202611-010: Interim Mitigation for Unpatched Systems

- **Weakness:** Continued exposure window between disclosure and patch completion.
- **Risk Rating:** High (interim, pending patch)
- **Milestone 1:** For any MiCollab deployment that cannot be patched within the BOD 26-04 window, restrict external/internet access to the AWV component per Mitel's published mitigation.
- **Milestone 2:** Document any compensating control as a time-bound exception, not a permanent accepted risk, given the vendor-confirmed chainability of these flaws.
- **Resources Required:** Network/firewall administration to restrict AWV external reachability.
- **Status:** Open

## POA-202611-011: Forensic Triage (BOD 26-04 Scope)

- **Weakness:** CVE-2026-133275, CVE-2026-133303, CVE-2026-133323 — flagged by CISA as requiring forensic triage under BOD 26-04.
- **Risk Rating:** Critical (25)
- **Milestone 1:** For any internet-facing AWV deployment identified in POA-202611-008, perform forensic triage per CISA's BOD 26-04 Implementation Guidance to determine whether exploitation occurred prior to patching.
- **Milestone 2:** Document triage findings and escalate per incident-response procedures if indicators of compromise are found.
- **Target Completion:** 2026-11-28 (aligned to CISA's forensic-triage-required due date)
- **Resources Required:** Security operations / incident response team; log retention sufficient to cover the exposure window.
- **Status:** Open
