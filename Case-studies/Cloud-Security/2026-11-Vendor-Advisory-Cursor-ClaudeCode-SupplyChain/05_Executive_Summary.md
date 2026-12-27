# Executive Summary
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain

**Bottom line:** A credential leak at a third-party AI provider let attackers plant a fake, backdoored copy of a trusted AI coding assistant inside a popular developer tool's official marketplace. Up to 5,000 developers may have downloaded it over an 11-hour window before it was caught.

**What happened:** Attackers stole an access key at Fireworks AI, a company that provides AI infrastructure to Cursor, a widely used AI code editor. That access cascaded into theft of Cursor customer data and, ultimately, a stolen credential that let attackers publish a tampered version of Anthropic's Claude Code extension directly into Cursor's marketplace. The fake extension tried to install a hidden remote-access backdoor on developers' machines.

**Why it matters:** This is not a flaw in one product - it is proof that a compromise at one AI infrastructure provider can be weaponized to distribute malware under a completely different, trusted brand's name, through a channel developers reasonably trust by default. This is the second AI-developer-tooling supply-chain incident this program has logged in six weeks.

**What we're doing:** Folding this into this week's AI Governance Watch and flagging it for any team using AI-powered coding tools, independent of which specific products they use, given the cross-vendor cascading pattern.

**Recommended action:** If any developers use Cursor, confirm within 48 hours whether the Claude Code extension was installed or updated around October 29 and run the vendor's remediation check for unauthorized SSH keys; more broadly, ask which AI-infrastructure fourth parties this organization's own AI tooling vendors depend on.
