# POA&M - Plan of Action & Milestones
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Audit all AI-agent-accessible repositories for unexpected changes to agent configuration files (rules, hooks, MCP definitions) | AppSec / Developer Platform Team | Critical | 2026-12-23 | Open |
| 2 | Rotate GitHub tokens, cloud credentials, and SSH keys for any account with planted or unexplained configuration changes | Identity / Security Engineering | Critical | 2026-12-23 | Open |
| 3 | Review CI/CD and cloud-access logs for anomalous activity tied to the credential-rotation timeline | Security Engineering / SOC | High | 2026-12-27 | Open |
| 4 | Cross-reference affected accounts against prior Shai-Hulud-lineage incident records (54% overlap documented in public reporting) | Security Engineering | High | 2026-12-27 | Open |
| 5 | Establish a mandatory human-review requirement for AI-agent configuration files before agent execution access is granted | AppSec / Developer Platform Team | Medium | 2027-01-31 | Open |
| 6 | Update AI-agent usage policy and developer training to cover this supply-chain risk class | Security Awareness / GRC | Medium | 2027-01-31 | Open |

**Specific remediation:** Audit every repository with AI-coding-agent access for unauthorized configuration changes, rotate credentials wherever found, and implement a mandatory review gate for AI-agent configuration files (rules, hooks, MCP server definitions) before an agent is permitted to execute against a repository — treating these files as a software-supply-chain artifact requiring the same scrutiny as a new dependency.
