# Executive Summary
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain

**Bottom line:** Attackers hijacked Microsoft's own official AI-agent development toolkit on the public Python package index and inserted a credential-stealing program that ran automatically, silently, the moment it was installed - no action by the developer required. It specifically hunted for cloud, source-control, and AI-platform credentials.

**What happened:** For a window on November 17, two tampered versions of Microsoft's "agent-framework" package were available for download from the official project. Anyone who installed them during that window had their Azure, AWS, GitHub, Docker, and AI-provider credentials silently collected and sent to an attacker-controlled server.

**Why it matters:** This is a first-party vendor package, the kind organizations trust by default because of the publisher's name. It is also the second AI-tooling supply-chain credential theft this program has tracked in six weeks. AI development environments routinely hold broad, high-value access to cloud and CI/CD systems, making them an increasingly attractive target precisely because of how much access they typically carry.

**What we're doing:** Treating this as a Top 3 risk this week and folding it into this week's AI Governance Watch given its direct relevance to how this organization evaluates trust in AI-tooling dependencies.

**Recommended action:** Confirm within 24 hours whether any environment installed "agent-framework" version 1.26.1 or 1.26.2; if so, rotate every credential that environment could reach and rebuild from the known-clean release rather than simply upgrading.
