# Risk Assessment
## Optimizely "OPTIMJACK" Script Compromise (CVE-2026-132224)

## Risk Scoring
| Method | Score | Rationale |
|---|---|---|
| Likelihood × Impact Matrix | 4 × 4 = 16 | High |
| CVSS | Not yet published by NVD at time of writing; CISA KEV listing itself confirms exploitation evidence meeting federal inclusion criteria | High (interim) |

**Likelihood = 4 (confirmed exploited, PoC/real-world evidence extensive):** CISA's KEV addition independently confirms active exploitation; the ~178-organization footprint demonstrates the exploitation was broad, not an isolated incident.
**Impact = 4 (significant data exposure, not full system compromise):** Impact is scoped to the content served through the Optimizely script — payment-card and crypto-wallet data at risk on any page where the script ran, and iOS exploit-kit delivery to mobile visitors — but does not extend to compromise of the customer organization's own backend systems or infrastructure.

## Risk Narrative
Unlike most findings in this register, the organization at risk here never had a vulnerability of its own to patch — the exposure exists entirely because the organization chose to embed a third-party SaaS script, and that vendor's own platform was compromised. The realistic exposure path is: any page where the Optimizely snippet is embedded (commonly marketing, landing, and in some documented cases payment or checkout pages) served attacker-controlled JavaScript to visiting browsers for the duration of the compromise window, with the specific payload (skimmer, wallet-swapper, or exploit kit) depending on page context and visitor platform. Because the compromise lived entirely within Optimizely's infrastructure, no amount of the customer organization's own patch management, vulnerability scanning, or endpoint security would have detected or prevented it — only third-party script monitoring (inventory plus content-change detection) could have surfaced the anomaly in near-real-time.

## Framework Control Gaps
- **CIS Control 16.4 (Establish and Manage an Inventory of Third-Party Software Components):** Most organizations cannot answer, on demand, which third-party scripts run on which of their pages — this is the first control gap this incident exposes.
- **PCI DSS 4.0 Requirement 6.4.3:** Explicitly requires inventorying and authorizing all payment-page scripts and justifying the business need for each — a requirement written precisely for this failure mode.
- **PCI DSS 4.0 Requirement 11.6.1:** Requires a change-and-tamper-detection mechanism for payment-page HTTP headers and script content at least weekly (or per risk-based methodology) — this would have detected the OPTIMJACK payload substitution.
- **NIST 800-53 SA-9 (External System Services):** Organizations should require vendors providing embedded page content to attest to and support content-integrity verification mechanisms.

## Residual Risk Statement
Residual risk for an organization using Optimizely is Medium-High until the organization confirms (a) whether it uses Optimizely at all, (b) on which pages, and (c) whether any indicators of compromise were present during the exposure window. For organizations with no payment-page exposure to the affected script, residual risk is lower but not zero, given the iOS exploit-kit payload's relevance to any visitor-facing page regardless of payment context.
