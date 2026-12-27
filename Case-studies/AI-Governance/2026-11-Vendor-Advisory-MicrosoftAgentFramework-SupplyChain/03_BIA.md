# Business Impact Analysis
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain

## Illustrative Scenario
An organization's AI/platform engineering team runs `pip install -U agent-framework` (or an unpinned dependency manifest) in a CI/CD pipeline or developer environment with access to Azure, GitHub, and other cloud/CI credentials, during the 2026-11-17 exposure window.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | Direct theft of cloud (Azure, AWS), source-control (GitHub), container (Docker), and AI-platform (Hugging Face, OpenAI) credentials |
| **Integrity** | High | Stolen CI/CD OIDC tokens (Azure DevOps, GitHub Actions) could enable unauthorized pipeline modifications or code injection in subsequent builds |
| **Availability** | Medium | Primary impact is credential theft, not direct service disruption, though downstream misuse of stolen cloud access could affect availability |
| **Regulatory** | Medium-High | Depending on what the stolen credentials could reach, downstream data exposure may trigger reportable-incident obligations |
| **Reputational** | Medium | First-party vendor package compromise affects trust in the AI-tooling supply chain broadly, not solely the immediate installing organization |
| **Financial** | Medium-High | Full credential rotation across every system the compromised environment's credentials could reach, plus potential fraudulent cloud/AI-usage charges if stolen tokens were misused before rotation (cf. the ~$740,000 Railway incident in the same broader attack wave) |

## Maximum Tolerable Downtime (MTD)
Not directly applicable (no service outage); the relevant time-to-remediate metric is credential rotation and environment rebuild, which should be initiated immediately upon confirming installation of 1.26.1 or 1.26.2 regardless of observed symptoms.

## Recovery Priority
1. Inventory all environments (developer machines, CI/CD runners, build images) for `agent-framework` 1.26.1 or 1.26.2 installations.
2. Isolate any affected environment immediately; do not run further Python/pip operations in it until secured.
3. Rotate all potentially exposed credentials: Azure managed-identity/DevOps tokens, AWS keys, GitHub tokens/OIDC, Docker registry credentials, Hugging Face and OpenAI API keys.
4. Search egress logs for the known exfiltration endpoint (`webhook[.]site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb`) to distinguish blocked attempts from completed transfers.
5. Rebuild affected environments from the known-clean 1.26.0 release rather than simply upgrading in place.
