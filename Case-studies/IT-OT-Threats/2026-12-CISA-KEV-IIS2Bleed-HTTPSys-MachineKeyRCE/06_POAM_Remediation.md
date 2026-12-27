# POA&M - Plan of Action & Milestones
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all IIS-hosting Windows Server/10/11 systems; confirm HTTP/2 or HTTP/3 enablement status | Infrastructure / Web Services Team | Critical | 2026-12-18 | Open |
| 2 | Deploy the correct per-edition KB (KB5134640 / KB5133464 / KB5134642 or equivalent) to every affected system | Infrastructure / Web Services Team | Critical | 2026-12-19 | Open |
| 3 | Rotate ASP.NET machine keys and web.config-stored credentials on every server exposed since 2026-12-08 | Security Engineering / App Owners | Critical | 2026-12-20 | Open |
| 4 | Where patching cannot complete by deadline, disable HTTP/2 and HTTP/3 in HTTP.sys as an interim workaround | Infrastructure / Web Services Team | High | 2026-12-19 | Open |
| 5 | Cross-reference Siemens SSA-774070 against OT/industrial-software asset inventory for affected Siemens products on the same Windows/IIS stack | OT Security / Asset Owners | High | 2026-12-23 | Open |
| 6 | Review IIS/application logs for anomalous multipart range requests and ViewState deserialization errors | Security Engineering / SOC | High | 2026-12-22 | Open |
| 7 | Migrate web.config secrets to a managed secret store where feasible to reduce future blast radius | Application Security | Medium | 2027-01-31 | Open |

**Specific remediation:** Patch every IIS-hosting Windows system to the correct per-edition December 2026 KB; rotate ASP.NET machine keys and any web.config-stored credentials on every server that was reachable from the internet or an untrusted segment since 2026-12-08, since patching does not invalidate already-disclosed key material; and disable HTTP/2/HTTP/3 as an interim measure anywhere patching cannot complete by 2026-12-19.
