# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all IIS servers (internet-facing and internal), including WSUS infrastructure | Infrastructure / Windows Server Team | Critical | 2026-12-16 | Open |
| 2 | Deploy the December 2026 Patch Tuesday update to every identified IIS instance, prioritizing internet-facing hosts | Infrastructure / Windows Server Team | Critical | 2026-12-17 | Open |
| 3 | Apply Azure WAF custom rule and disable legacy .NET path handling on any instance pending patch deployment | Cloud Security / Network Security | Critical | 2026-12-16 | Open |
| 4 | Review IIS/web server logs for exploitation indicators predating patch deployment | Security Engineering / SOC | Critical | 2026-12-19 | Open |
| 5 | Confirm WSUS specifically has been patched given its explicit exposure and role in patch distribution | Infrastructure / Windows Server Team | Critical | 2026-12-17 | Open |
| 6 | Review and remediate legacy applications without a modern TargetFramework setting | Application Development / Platform Engineering | High | 2027-01-16 | Open |

**Specific remediation:** Apply the December 2026 Patch Tuesday update to every IIS server, with particular urgency for internet-facing hosts and WSUS infrastructure; apply WAF-layer compensating controls to any instance pending patch deployment; and review logs for exploitation predating remediation.
