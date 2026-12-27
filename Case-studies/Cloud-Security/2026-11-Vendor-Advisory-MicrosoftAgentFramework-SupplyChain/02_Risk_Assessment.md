# Risk Assessment
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 4 - PoC public / confirmed in the wild | Confirmed live distribution via the official PyPI project for a defined window; not a theoretical supply-chain risk |
| Impact | 4 - Significant data exposure | Credential theft across Azure, AWS, GitHub, Docker, Hugging Face, and OpenAI, including cloud identity tokens; scored one point below maximum given no confirmed downstream full-environment takeover disclosed as of this report |
| Risk Score | 16 | Likelihood (4) x Impact (4) |
| Risk Rating | **High** | 10-19 band |

## Control Gap Analysis
- **Software supply-chain trust assumptions:** Failed - organizations commonly extend elevated trust to first-party vendor-published packages (here, Microsoft's own project); this incident shows that trust assumption does not eliminate the need for independent verification (pinning, hash verification, SBOM review).
- **Dependency pinning:** At risk for any organization auto-upgrading to the latest `agent-framework` release without pinning to a known-good version or verifying package hashes.
- **Runtime behavior monitoring:** Weak - the credential stealer executed automatically at Python startup via `.pth` file mechanisms, independent of whether the package was imported; detection relies on egress monitoring or endpoint behavioral detection rather than static code review of the "used" package surface.
- **Secrets exposure in developer/CI environments:** At risk - the targeted credential set (cloud, CI/CD OIDC tokens, source-control) reflects the reality that AI-agent developer environments routinely hold broad, high-value credential access.

## Residual Risk
Residual risk remains **Medium-High** for any organization that installed the malicious versions during the exposure window, pending full credential rotation and environment rebuild; residual risk drops to Low-Medium for organizations that pin dependencies and did not install 1.26.1/1.26.2, contingent on continued monitoring given the unresolved root cause of the publishing-access compromise.
