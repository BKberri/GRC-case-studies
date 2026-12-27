# POA&M - Plan of Action & Milestones
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory which developers use Cursor and whether the Claude Code extension was installed/updated around 2026-10-29 (versions 2.1.312/2.1.313) | Platform Engineering / Developer Tooling Owner | High | 2026-11-26 | Open |
| 2 | Run Cursor's published remediation check for unauthorized SSH keys/persistence artifacts on any potentially affected developer system | Security Engineering | High | 2026-11-27 | Open |
| 3 | Rotate credentials for any developer account or system where exposure cannot be ruled out | Identity/Security Engineering | Medium | 2026-11-28 | Open |
| 4 | Map the organization's own AI-tooling vendors' fourth-party AI-infrastructure dependencies (e.g., inference/training providers) as a distinct TPRM risk category | AI Governance / GRC | Medium | 2026-12-15 | Open |
| 5 | Require independent integrity verification (signature/hash check) for AI-coding-tool extensions beyond marketplace-level trust alone | Platform Engineering | Medium | 2026-12-20 | Open |

**Specific remediation:** Treat any developer system that installed the Claude Code extension via Cursor's marketplace during the 2026-10-29 exposure window as requiring an explicit SSH-backdoor check per Cursor's published guidance, rather than assuming absence of symptoms means absence of compromise.
