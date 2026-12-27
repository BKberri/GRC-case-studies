# Threat Intelligence Report — Optimizely Web Experimentation "OPTIMJACK" Script Compromise

## CVE Details

| Field | Value |
|---|---|
| **CVE ID** | CVE-2026-132224 |
| **Vulnerability Name** | External Control of Critical State Data (Optimizely Web Experimentation) |
| **Affected Vendor/Product** | Optimizely Web Experimentation (A/B testing / experimentation SaaS platform; scripts embedded on customer websites) |
| **Date Added to KEV** | 2026-11-24 |
| **Incident First Reported** | 2026-11-16 (vendor/Help Net Security reporting); logged register-only by this program on 2026-11-23 pending CVE confirmation |
| **Exploitation Type** | Unauthorized modification of hosted third-party script content served to visitor browsers |

## Executive Overview
Optimizely's Web Experimentation platform serves JavaScript snippets that customer websites embed to run A/B tests and personalization experiments. An attacker exploiting CVE-2026-132224 (external control of critical state data governing which script content Optimizely serves) was able to inject malicious payloads into scripts delivered through this mechanism, reaching the visitor-facing pages of roughly 178 organizations without any action required by those organizations beyond having previously embedded the standard Optimizely snippet. Delivered payloads included a payment-card skimmer, a cryptocurrency-wallet swapper, and an iOS exploit kit. CISA's 2026-11-24 KEV addition confirms this vulnerability met the agency's active-exploitation evidentiary bar, independently corroborating the vendor/press reporting this program first logged on 2026-11-16/23.

## Technical Details
- **CVE ID:** CVE-2026-132224 (External Control of Critical State Data)
- **Affected product:** Optimizely Web Experimentation, delivered via customer-embedded script tags
- **Vulnerability type:** The attacker could influence state data controlling served script content — functionally a content-supply-chain compromise at the SaaS platform level, not a flaw in any individual customer's own code
- **Exploitation status:** Confirmed actively exploited; KEV-listed 2026-11-24
- **Scope of impact:** ~178 organizations reported affected, including BBC, CNN, Zoom, and HSBC, spanning media, technology, and financial-services sectors
- **Payloads observed:** payment-card skimmer (targeting checkout/payment pages), cryptocurrency-wallet swapper (substituting attacker wallet addresses in crypto-payment flows), and an iOS exploit kit (targeting mobile visitors)
- **MITRE ATT&CK:** T1195.002 (Supply Chain Compromise: Compromise Software Supply Chain), T1659 (Content Injection), T1189 (Drive-by Compromise) for end-visitor impact

## Root Cause
The root cause sits entirely at the SaaS vendor layer: customer organizations had no mechanism to independently verify or detect unauthorized changes to script content served from Optimizely's own infrastructure, because the trust model for an embedded third-party script is inherently "whatever the vendor serves, the browser executes," absent an explicit client-side integrity control (such as Subresource Integrity, which is difficult to apply to dynamically-served experimentation scripts by design, or a Content Security Policy restrictive enough to catch unexpected script behavior).

## Intelligence Source Links
- Help Net Security (original incident reporting): referenced in this program's 2026-11-23 register-only entry (RR-163)
- CISA KEV catalog addition, 2026-11-24: https://www.cisa.gov/news-events/alerts/2026/11/24/cisa-adds-three-known-exploited-vulnerabilities-catalog
- CVE record: https://www.cve.org/CVERecord?id=CVE-2026-132224

## Risk Rating
**High** — confirmed active exploitation at scale (~178 organizations) via a third-party script supply-chain vector, CISA KEV-confirmed, with clear PCI-DSS implications for any affected organization running payment pages. Rated High rather than Critical because the organization's own systems are not directly compromised — the exposure runs through a vendor dependency the organization can audit and, if necessary, remove, rather than a flaw in owned infrastructure.
