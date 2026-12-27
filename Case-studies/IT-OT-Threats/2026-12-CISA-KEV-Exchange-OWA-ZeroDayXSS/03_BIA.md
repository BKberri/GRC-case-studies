# Business Impact Analysis
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS

## Illustrative Scenario
An organization operating on-premises Exchange Server (SE, 2016, or 2019) with Outlook Web Access exposed to internet-based or internal email traffic, where staff routinely access mail through a browser.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | High | Attacker-controlled JavaScript executing in a victim's OWA session can read mail content as that user, exposing whatever sensitive correspondence sits in the mailbox |
| **Integrity** | High | The same session access allows sending mail as the victim, enabling internal phishing, business email compromise, or fraudulent instructions that appear to originate from a trusted internal sender |
| **Availability** | Low | The vulnerability does not directly affect Exchange server availability; impact is session/account-level, not infrastructure-level |
| **Regulatory** | Medium-High | Mail content frequently contains regulated data (PII, financial details, protected health information); unauthorized read access via a compromised OWA session is a credible breach-notification trigger depending on mailbox contents |
| **Reputational** | Medium-High | Internal business-email-compromise incidents stemming from a compromised executive or finance-team mailbox carry outsized reputational and financial risk relative to the technical simplicity of the initial vector |
| **Financial** | Medium | Incident response, mitigation deployment, and potential BEC-driven fraud losses if an attacker successfully impersonates a finance or executive mailbox |

## Maximum Tolerable Downtime (MTD)
Not an availability-impacting finding in the traditional sense; however, the appropriate operational standard is 0–2 days to deploy the EM Service mitigation or EOMT across all affected Exchange servers, given the federal remediation deadline has already passed and exploitation is confirmed active.

## Recovery Priority
1. Inventory all on-premises Exchange servers (SE, 2016, 2019) and confirm Exchange build level/CU currency.
2. Deploy the EM Service mitigation where eligible (SE, June 2026 CU+, EM Service enabled); run EOMT with the CVE-2026-42897 parameter everywhere else, including air-gapped systems.
3. Review OWA access and mail-send logs for indicators of session hijacking or anomalous mail-send activity, particularly from executive, finance, and IT-admin mailboxes.
4. Brief staff on the crafted-email vector and reinforce caution with unexpected or unusual emails pending a permanent patch.
5. Track Microsoft's permanent-patch release and schedule immediate deployment once available.
