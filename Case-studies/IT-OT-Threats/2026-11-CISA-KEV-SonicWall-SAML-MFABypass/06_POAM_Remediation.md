# POA&M — Plan of Action & Milestones
## 2026-11-CISA-KEV-SonicWall-SAML-MFABypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Apply SonicWall's patch for CVE-2026-19868 to all SonicOS SSL-VPN appliances with SAML MFA configured | Network/Infra Owner | Critical | 2026-11-19 | Open |
| 2 | Retroactively audit SSL-VPN authentication logs for the exposure window (confirmed KEV addition 2026-11-06, exposure may predate it) for sessions lacking verifiable MFA challenge completion | Security Operations | Critical | 2026-11-20 | Open |
| 3 | Force credential and session rotation for any account flagged in the log audit | Identity/IAM Team | Critical | 2026-11-21 | Open |
| 4 | Evaluate and deploy additional network-layer compensating controls (IP allowlisting, device posture checks) for the SSL-VPN gateway as defense-in-depth beyond MFA | Network Security | High | 2026-12-05 | Open |
| 5 | Add a standing monthly KEV-catalog look-back check (comparing this program's logged entries against the full KEV list) to catch report-period gaps closer to real time | GRC Program / Monitoring Process | Medium | 2026-12-01 | Open |

**Specific remediation:** Apply SonicWall's documented patch for CVE-2026-19868 and complete the retroactive VPN-log audit — "ensure MFA is enabled" is insufficient guidance here, since MFA was already enabled and still bypassed.
