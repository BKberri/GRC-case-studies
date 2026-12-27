# Risk Assessment
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 4 - PoC public / confirmed in the wild | Confirmed multi-stage compromise with public, detailed vendor disclosure; not theoretical |
| Impact | 4 - Significant data exposure | Up to 5,000 developers exposed to a backdoor payload, plus confirmed theft of customer support data, credentials, and source-code metadata; scored below maximum because coding errors limited the backdoor's functional success and overall affected-user percentage was small |
| Risk Score | 16 | Likelihood (4) x Impact (4) |
| Risk Rating | **High** | 10-19 band |

## Control Gap Analysis
- **Fourth-party risk management:** Failed - a credential leak at a third-party AI inference provider (Fireworks AI) cascaded into a direct compromise of Cursor's own marketplace-publishing credentials, illustrating that fourth-party AI-infrastructure dependencies carry risk the primary vendor relationship may not fully account for.
- **Data minimization for AI-agent logs:** At risk - historical coding-agent traces retained unredacted API credentials; traces containing secrets should be scrubbed or redacted before being shared with any downstream processing partner.
- **Privacy Mode as a control, not a default:** Noted - only users without Privacy Mode enabled had traces exposed, meaning the control existed but exposure depended on user-level opt-in rather than a secure-by-default posture.
- **Marketplace-publishing credential protection:** Failed - a single compromised credential was sufficient to push malicious content directly into a widely-trusted developer marketplace under another vendor's brand name.
- **Extension/package integrity verification:** At risk for any developer who installs extensions without independent signature or hash verification beyond marketplace trust alone.

## Residual Risk
Residual risk remains **Medium** for organizations whose developers use Cursor, pending confirmation that no affected systems retain the SSH backdoor artifacts and that all customer-shared credentials on file with Cursor support have been rotated. Residual risk is **Low-Medium** for organizations not using Cursor but using Fireworks AI or similarly structured AI-infrastructure fourth parties, given the demonstrated cascading-compromise pattern.
