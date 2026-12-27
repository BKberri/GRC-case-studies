# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all on-premises Exchange servers (SE/2016/2019) and confirm build/CU level | Messaging/Infrastructure Team | Critical | 2026-12-16 | Open |
| 2 | Deploy EM Service mitigation on eligible SE servers (June 2026 CU+, EM Service enabled) | Messaging/Infrastructure Team | Critical | 2026-12-17 | Open |
| 3 | Run EOMT with the CVE-2026-42897 parameter on all ineligible/air-gapped servers | Messaging/Infrastructure Team | Critical | 2026-12-17 | Open |
| 4 | Review OWA access and mail-send logs for anomalous activity, prioritizing executive/finance/IT-admin mailboxes | Security Engineering / SOC | Critical | 2026-12-18 | Open |
| 5 | Issue staff advisory on the crafted-email vector pending a permanent patch | Security Awareness / Communications | High | 2026-12-16 | Open |
| 6 | Track Microsoft's permanent-patch release and schedule immediate deployment once available | Messaging/Infrastructure Team | High | Ongoing — no committed vendor date | Open |

**Specific remediation:** Deploy the Exchange Emergency Mitigation Service (or EOMT with the CVE-2026-42897 parameter where EM Service is ineligible) on every on-premises Exchange Server Subscription Edition, 2016, and 2019 instance; review OWA/mail-send logs for exploitation indicators; and apply Microsoft's permanent patch immediately upon release, since all current mitigations are explicitly interim.
