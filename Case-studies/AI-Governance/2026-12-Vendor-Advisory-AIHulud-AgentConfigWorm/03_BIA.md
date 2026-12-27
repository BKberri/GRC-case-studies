# Business Impact Analysis
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm

## Illustrative Scenario
An organization whose developers use AI coding agents (Claude Code, Gemini CLI, Cursor, VS Code AI extensions, or similar) against internal or open-source GitHub repositories, where agent configuration files (rules, hooks, MCP server definitions) are not reviewed before the agent is allowed to act on them.

## Business Impact Dimensions
| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | High | Confirmed theft of GitHub tokens, cloud credentials, and SSH keys exposes source code, CI/CD pipelines, and any cloud infrastructure those credentials can reach |
| **Integrity** | High | Self-replicating propagation into further repositories using stolen credentials can plant additional malicious code or configuration beyond the initial compromise |
| **Availability** | Low-Medium | Not primarily a denial-of-service threat, though cloud-credential misuse could enable resource abuse or service disruption downstream |
| **Regulatory** | Medium | Source-code and credential exposure is not itself a traditional PII breach-notification trigger, but downstream cloud-credential misuse reaching regulated data would be |
| **Reputational** | Medium-High | As a named, actively-covered campaign (TechCrunch, Air Security) targeting the specific AI coding tools widely adopted across the industry in 2026, an organization confirmed compromised via this campaign faces above-average press scrutiny |
| **Financial** | Medium-High | Credential rotation, source-code and CI/CD pipeline audit, and potential cloud-resource-abuse cleanup across every repository with planted configuration |

## Maximum Tolerable Downtime (MTD)
Not a traditional availability finding; the operative standard is 0–2 days to complete an organization-wide audit of AI-agent configuration files across all repositories with AI-agent access, given the campaign's demonstrated propagation speed (345 repositories in 44 minutes once a foothold is obtained).

## Recovery Priority
1. Audit all repositories with AI-coding-agent access for unexpected or unreviewed changes to agent configuration files (rules, hooks, MCP server definitions, CLAUDE.md/AGENTS.md-equivalent files).
2. Rotate GitHub tokens, cloud credentials, and SSH keys for any developer account whose repositories show planted configuration or unexplained configuration changes.
3. Review CI/CD pipeline and cloud-access logs for anomalous activity correlated with the credential-rotation timeline.
4. Establish a mandatory review step for AI-agent configuration files before granting agent execution access to a repository, treating these files as a supply-chain surface equivalent to a dependency manifest.
5. Cross-reference affected or at-risk accounts against the 54% overlap with prior Shai-Hulud-lineage campaigns; any account previously flagged in an npm-ecosystem Shai-Hulud incident should be treated as higher-priority for this audit.
