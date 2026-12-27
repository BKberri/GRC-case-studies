# Business Impact Analysis
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE

## Illustrative Scenario
An organization running IIS on Windows Server (2019/2022/2025) or Windows 10/11 workstations with HTTP/2 or HTTP/3 enabled, hosting internet-facing or internally-trusted web applications — including any Siemens industrial software built on the same Windows/IIS stack.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | High | web.config disclosure exposes connection strings, API keys, and other application secrets in addition to ASP.NET machine keys |
| **Integrity** | High | Stolen machine keys enable forged ViewState payloads, which — per the claimed exploit chain — deserialize into arbitrary remote code execution, giving an attacker full control over application logic and data |
| **Availability** | Medium | Not a direct denial-of-service flaw, but a successful RCE chain typically precedes ransomware deployment or service disruption |
| **Regulatory** | High | Machine-key and application-secret disclosure on any system processing regulated data (PII, payment data, health information) is a credible breach-notification trigger; OT-adjacent Siemens-affected systems may additionally implicate sector-specific regulatory reporting |
| **Reputational** | Medium-High | A publicly-documented, named vulnerability ("IIS2Bleed") with public PoC code carries elevated scrutiny risk if an affected organization is later found to have been breached via this specific, well-covered flaw |
| **Financial** | High | Full RCE on IIS infrastructure is a standard initial-access vector for ransomware operators; incident response, forensic investigation, and mandatory key-rotation-and-re-issuance across potentially many applications carry material cost |

## Maximum Tolerable Downtime (MTD)
0–3 days for patch deployment to match the federal remediation deadline (2026-12-19); key rotation should proceed in parallel, not sequentially after patching, since the exposure window (public disclosure 2026-12-10 to patch verification) is the operative risk period regardless of patch-deployment speed.

## Recovery Priority
1. Patch every IIS-hosting Windows Server/Windows 10/11 system to the correct KB for its edition (KB5134640 / KB5133464 / KB5134642, verified per-system against Microsoft's advisory).
2. In parallel, rotate ASP.NET machine keys and any web.config-stored credentials on every server that was internet-exposed or reachable from an untrusted segment at any point between 2026-12-08 (patch release) and confirmed-patched status — treat 2026-12-10 (public PoC date) as the hard exposure-start date for risk purposes.
3. Where immediate patching is not possible, disable HTTP/2 and HTTP/3 in HTTP.sys as an interim compensating control, accounting for the operational impact to gRPC and other HTTP/2-dependent services.
4. Cross-reference Siemens advisory SSA-774070 against the OT/industrial-software asset inventory to identify any Siemens products requiring the same patch-and-key-rotation treatment.
5. Review IIS and application logs for anomalous multipart range requests over HTTP/2/HTTP/3 and any ViewState deserialization errors consistent with the published exploit chain.
