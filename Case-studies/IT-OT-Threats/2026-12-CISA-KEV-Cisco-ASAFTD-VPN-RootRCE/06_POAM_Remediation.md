# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-Cisco-ASAFTD-VPN-RootRCE

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all ASA/FTD devices; record exact running version | Network Security / Infrastructure Team | Critical | 2026-12-18 | Open |
| 2 | Patch or migrate every device to a fixed release (ASA 9.20.4.54 / 9.22.3.50 / 9.24.10.3; FTD 7.4.12-HZ-3+ / 7.6.10-ES-1+ / 10.1.1 hotfix) | Network Security / Infrastructure Team | Critical | 2026-12-19 | Open |
| 3 | Disable remote-access VPN (webvpn/IKEv2 client services) on any device that cannot be patched by the deadline | Network Security / Infrastructure Team | Critical | 2026-12-19 | Open |
| 4 | Review VPN web-server and device-reload logs from November 2026 forward for exploitation indicators | Security Engineering / SOC | Critical | 2026-12-20 | Open |
| 5 | Treat any device confirmed vulnerable prior to November 2026 as a suspected-compromise case; initiate forensic review | Incident Response | High | 2026-12-22 | Open |
| 6 | Extend version audit to companion CVEs (CVE-2026-131525/131526/131527/131529) in the same VPN subsystem | Network Security / Infrastructure Team | High | 2026-12-23 | Open |
| 7 | Update patch-prioritization process to flag vendor "hardening" releases for the same review rigor as CVE-linked advisories | GRC / Vulnerability Management | Medium | 2027-01-15 | Open |

**Specific remediation:** Patch or migrate every Cisco Secure Firewall ASA/FTD device to a fixed release (ASA 9.20.4.54, 9.22.3.50, or 9.24.10.3; FTD via hotfix 7.4.12-HZ-3, 7.6.10-ES-1, or the 10.1.1 platform-specific hotfix) by 2026-12-19; for any device that cannot be patched by then, disable remote-access SSL VPN/IKEv2 client services as the only available compensating control; and review logs from November 2026 forward for indicators of exploitation given Cisco's confirmed active-exploitation timeline.
