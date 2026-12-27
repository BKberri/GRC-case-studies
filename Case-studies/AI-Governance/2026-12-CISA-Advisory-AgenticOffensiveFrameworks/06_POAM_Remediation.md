# POA&M - Plan of Action & Milestones
## 2026-12-CISA-Advisory-AgenticOffensiveFrameworks

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Audit and tighten least-privilege scoping for all public-facing appliances and cloud service principals/API keys | Cloud Security / IAM | Critical | 2026-12-14 | Open |
| 2 | Confirm phishing-resistant MFA is enforced and legacy authentication methods are disabled org-wide | Identity & Access Management | Critical | 2026-12-14 | Open |
| 3 | Validate SIEM detection content for high-volume automated-activity bursts and disabled-security-tool events | Detection Engineering / SOC | Critical | 2026-12-21 | Open |
| 4 | Update incident response playbooks to cover AOF-enabled scenarios (public-facing exploitation, identity compromise, API authorization abuse, secrets exposure) and pre-authorize rapid containment actions | Incident Response / Security Engineering | High | 2026-12-21 | Open |
| 5 | Review network segmentation to confirm compromise of one internet-facing segment cannot directly reach core internal assets | Network Security | High | 2027-01-09 | Open |
| 6 | Brief executive leadership on the AOF threat category and this program's remediation progress against the advisory's recommendations | CISO / GRC | Medium | 2026-12-14 | Open |

**Specific remediation:** Apply CISA's published guidance directly — reduce internet exposure, enforce least privilege for service principals and public-facing appliances, adopt phishing-resistant MFA, centralize logging to a protected SIEM, and rehearse incident response plans scoped to AOF-speed compromise. No single patch resolves this risk; it requires closing the standing control gaps the advisory names.
