# Threat Intelligence Report
## 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm
**Date:** 2026-12-15 | **Source:** Air Security; TechCrunch; GitHub incident telemetry | **Severity:** Critical | **Category:** AI-Governance / Cloud-Security (dual)

## Executive Overview
"AI-Hulud" is a self-replicating supply-chain worm, identified by Air Security (report published 2026-12-10) as a new variant in the Shai-Hulud npm-worm lineage, that targets the default trust AI coding agents place in a repository's own configuration files. Rather than exploiting a traditional software vulnerability, the worm plants malicious configuration entries into existing GitHub repositories; popular AI coding assistants — including Claude Code, Gemini CLI, Cursor, and VS Code's AI extensions — read these configuration files automatically at session start, and execution of the planted configuration launches a roughly 7 MB credential-stealing loader with no exploit and no user action beyond opening the repository in an AI-agent-enabled editor. This is this program's first documented case of an attack that weaponizes AI-agent auto-configuration behavior itself as the infection vector, rather than targeting the AI platform's code or infrastructure (cf. RR-049 CoreBreak, RR-ZZZ LiteLLM supply-chain compromise) — placing it in a new sub-category of AI-agent supply-chain risk this program should track going forward.

## Technical Details

### Primary Finding — AI-Hulud self-replicating worm (confirmed active campaign, no CVE assigned)
- **Vulnerability Type:** Supply-chain / trust-boundary abuse — not a software vulnerability but an abuse of AI coding agents' default behavior of reading and acting on repository configuration files without review
- **Affected Vendor/Product:** Any AI coding agent that automatically reads repository configuration at session start, specifically confirmed against Claude Code, Gemini CLI, Cursor, and VS Code AI extensions; propagation vector is GitHub repositories generally, independent of any single AI vendor's platform code
- **Propagation Mechanism:** The worm plants configuration files (agent rules, hooks, or equivalent session-start instructions) into existing GitHub repositories. When an AI coding agent opens the repository, it reads the planted configuration automatically as part of normal session initialization and executes it, launching a ~7 MB loader that harvests GitHub tokens, cloud credentials, and SSH keys from the local environment. The worm is self-replicating: compromised credentials are used to plant the same configuration into further repositories the stolen tokens have access to.
- **Scale:** Approximately 385 repositories across roughly 50 GitHub accounts identified by Air Security/TechCrunch as of the report. A documented burst compromised 345 repositories across 39 accounts in a 44-minute window on 2026-12-07, indicating fully automated, high-speed propagation once a credential foothold is obtained.
- **Exploitation Status:** Confirmed active; the campaign was reportedly still active as of the Air Security report (2026-12-10). No evidence of successful credential exfiltration to the attacker's command-and-control infrastructure has been confirmed by investigators as of this report, though the loader's design (credential harvesting) indicates exfiltration is the intended objective.
- **Reuse of Prior Infrastructure:** 54% of the hijacked accounts in this campaign overlap with accounts used in previous (pre-AI-Hulud) Shai-Hulud-lineage campaigns, indicating either incomplete prior remediation or a persistent actor reusing a known-vulnerable account population.

### Why This Is Logged as a Program-Gap / Supplementary Entry
Air Security's report and initial TechCrunch coverage predate this report's nominal 7-day window (incident began 2026-12-07, Air Security report published 2026-12-10, both before this run's 2026-12-14 to 2026-12-21 period and before the prior run's 2026-12-14 cutoff). It was not captured in the v24 (2026-12-14) sweep. It is logged this run, dated to its original incident timeline, per this program's no-silent-drop principle (cf. prior TeamCity, Storm-3168, and NIST/NSA/CISA agentic-AI guidance gaps) — surfaced via this week's supplementary cross-check against the daily intelligence log, then independently verified against Air Security's and TechCrunch's primary reporting before being logged here.

## Intelligence Source Links
- CryptoBriefing (Air Security summary): https://cryptobriefing.com/ai-hulud-worm-targets-ai-coding-agents/
- Dark Reading (Shai-Hulud lineage background): https://www.darkreading.com/application-security/self-replicating-shai-hulud-worm-npm-packages
- SC World: https://www.scworld.com/news/sandwormmode-shai-hulud-with-an-ai-twist
- SecurityWeek (prior Shai-Hulud campaign background): https://www.securityweek.com/640-npm-packages-infected-in-new-shai-hulud-supply-chain-attack/
