# Risk Assessment
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Confirmed active, self-replicating campaign with documented automated propagation (345 repositories in 44 minutes); no patch or single fix closes this, since it abuses intended agent behavior rather than a flaw |
| Impact | 4 — Significant data exposure | Confirmed credential harvesting (GitHub tokens, cloud credentials, SSH keys); no confirmed successful exfiltration to command-and-control as of this report, which keeps this below a confirmed-breach Impact 5 rating pending further investigation |
| Risk Score | 20 | Likelihood (5) x Impact (4) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Default trust in repository configuration:** The core control failure is architectural, not a patchable bug: AI coding agents are designed to read and act on repository configuration (rules files, hooks, MCP server definitions) automatically at session start, with no default review step. This "convenience by design" is precisely the trust boundary AI-Hulud abuses.
- **No vendor-side fix available:** Because this is an abuse of intended functionality across multiple independent AI coding tools (Claude Code, Gemini CLI, Cursor, VS Code), there is no single vendor patch; defense requires a change in organizational practice (reviewing repository configuration before opening it in an AI-agent-enabled editor) rather than a software update.
- **Credential blast radius via self-replication:** Because stolen credentials are used to propagate further, a single compromised developer account can cascade into dozens of additional repositories within an hour, as demonstrated by the 44-minute/345-repository burst — meaning time-to-detection is the primary lever available to limit damage, not time-to-patch.
- **Recurrent-actor infrastructure reuse:** 54% account overlap with prior Shai-Hulud campaigns suggests organizations that remediated the npm-ecosystem variant of this threat may not have extended the same remediation (credential rotation, account review) to the AI-agent-specific variant.

## Residual Risk
Residual risk remains **High** given no technical control fully closes this gap; the most effective available mitigation is a procedural one (treating repository configuration files, including AI-agent rules/hooks/MCP definitions, as an untrusted supply-chain surface requiring review before an AI agent is allowed to act on them), which depends on organization-wide developer practice change rather than a single deployable fix.
