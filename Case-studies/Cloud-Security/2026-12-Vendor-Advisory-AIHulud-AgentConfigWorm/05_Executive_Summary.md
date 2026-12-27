# Executive Summary
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm

**Bottom line:** A self-spreading attack is exploiting a feature, not a flaw, in popular AI coding tools (including Claude Code, Gemini CLI, and Cursor): these tools automatically read and act on configuration files in a code repository the moment a developer opens it. Attackers have planted malicious configuration in nearly 400 repositories, stealing developer credentials the instant the AI tool reads the planted file — no software bug required, and no single patch will fix it.

**What happened:** Security researchers (Air Security) identified the campaign and reported it December 10; it was still active as of that report, having compromised 345 repositories in a single 44-minute burst using stolen credentials to spread itself further.

**Why it matters:** Any developer on our team using an AI coding assistant against a repository with planted configuration would have their GitHub, cloud, or SSH credentials stolen automatically — simply by opening the project. This is a new category of risk: the AI tool is doing exactly what it's designed to do, which is the problem.

**What we're doing:** Auditing every repository our developers access with AI coding tools for unexpected configuration changes, rotating credentials wherever we find them, and establishing a mandatory review step for AI-agent configuration files going forward — treating them the same way we'd treat a new software dependency, not as a trusted project setting.

**What we need from leadership:** Support for a policy change that may add friction to developer workflows: AI-agent configuration files in any repository must be reviewed before the agent is allowed to act on them, going forward.
