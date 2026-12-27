# POA&M - Plan of Action & Milestones
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Inventory all environments for `agent-framework` 1.26.1/1.26.2 installations (CI/CD images, developer machines, build caches) | AI/MLOps Infrastructure Owner | Critical | 2026-11-25 | Open |
| 2 | Isolate and rebuild any confirmed-affected environment from the known-clean 1.26.0 release | Platform Engineering | Critical | 2026-11-26 | Open |
| 3 | Rotate all potentially exposed credentials (Azure, AWS, GitHub, Docker, Hugging Face, OpenAI; Azure DevOps and GitHub Actions OIDC tokens) | Cloud Security / Identity Team | Critical | 2026-11-27 | Open |
| 4 | Search egress logs for the known exfiltration endpoint (webhook.site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb) | Detection Engineering / SOC | High | 2026-11-27 | Open |
| 5 | Implement dependency hash-pinning / SBOM verification for AI-agent tooling packages specifically, not only general application dependencies | AI Governance / Platform Engineering | High | 2026-12-10 | Open |
| 6 | Add a standing AI-tooling-supply-chain-compromise scenario to the incident-response runbook library | AI Governance / GRC | Medium | 2026-12-15 | Open |

**Specific remediation:** Treat any environment that ran `pip install`/upgrade against `agent-framework` on 2026-11-17 as potentially compromised regardless of observed symptoms; the malware's automatic, import-independent execution means absence of visible issues does not confirm absence of compromise.
