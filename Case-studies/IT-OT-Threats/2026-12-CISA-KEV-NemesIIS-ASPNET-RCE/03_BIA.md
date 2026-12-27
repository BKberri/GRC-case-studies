# Business Impact Analysis
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE

## Illustrative Scenario
An organization running internet-facing or internally-exposed Microsoft IIS servers hosting ASP.NET applications on the .NET Framework, including any Windows Server Update Services (WSUS) infrastructure.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | Unauthenticated RCE grants full code-execution access to the IIS server and any data or credentials reachable from it |
| **Integrity** | Severe | Arbitrary code execution allows full modification of hosted applications, web content, and any backend systems the server can reach |
| **Availability** | Severe | A successfully exploited server can be taken offline, used for further lateral movement, or repurposed as attack infrastructure (webshell deployment, botnet node) |
| **Regulatory** | High | Any regulated data processed or stored by the compromised web application or reachable backend systems is at risk, with associated breach-notification exposure |
| **Reputational** | High | Public-facing web infrastructure compromise is often externally visible (defacement, webshells, outbound attack traffic) and attracts rapid public and customer attention |
| **Financial** | High | Incident response, forensic investigation, and potential downstream compromise remediation costs scale with the number of affected internet-facing hosts |

## Maximum Tolerable Downtime (MTD)
0–2 days given confirmed mass exploitation at internet scale and an already-elapsed CISA federal remediation deadline; any unpatched, internet-facing IIS host should be treated as presumptively targeted.

## Recovery Priority
1. Inventory all IIS servers (internet-facing and internal), with specific attention to WSUS infrastructure and legacy applications without a modern TargetFramework setting.
2. Confirm the December 2026 Patch Tuesday update is deployed on every identified instance; prioritize internet-facing hosts first.
3. For instances that cannot be immediately patched, apply the Azure WAF custom rule (where applicable) and disable legacy .NET path handling as interim compensating controls.
4. Review IIS and web server logs for indicators of exploitation predating patch deployment (anomalous request paths, unexpected process spawns from the IIS worker process, webshell artifacts).
5. Treat any confirmed pre-patch exposure window as a potential compromise requiring forensic review, not merely a patch-and-close action.
