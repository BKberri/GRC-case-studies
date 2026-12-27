# POA&M — Plan of Action & Milestones
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Apply Cisco's fix/configuration change disabling external entity resolution in the OCI XML Parser on all BroadWorks instances | Platform/Infra Owner | Critical | 2026-11-24 (CISA deadline) | Open |
| 2 | Rotate the BroadWorks system identity private key and all SSL credential sets on any instance with provisioning-interface exposure | Security Engineering | Critical | 2026-11-24 | Open |
| 3 | Audit provisioning-server network exposure for unauthenticated directory listings or other unintended exposure (per Malbear Labs' observed attack path) | Network/Infra Security | Critical | 2026-11-20 | Open |
| 4 | Notify and coordinate credential-rotation confirmation with all downstream tenant organizations dependent on the affected infrastructure | Vendor/Third-Party Risk Management | High | 2026-11-24 | Open |
| 5 | Add a vendor-risk questionnaire item for telecom/UC providers: "Confirm BroadWorks CVE-2026-20320 patch and credential-rotation status" | GRC / Vendor Risk | High | 2026-11-30 | Open |
| 6 | Review XML parser configurations across other carrier-grade/legacy platforms in the environment for similarly permissive default entity-resolution settings | Application Security | Medium | 2026-12-15 | Open |

**Specific remediation:** Apply the Cisco PSIRT-documented configuration change (disable external XML entity resolution on OCI-P) and rotate the identified credential set — generic "patch promptly" guidance is insufficient given confirmed credential theft.
