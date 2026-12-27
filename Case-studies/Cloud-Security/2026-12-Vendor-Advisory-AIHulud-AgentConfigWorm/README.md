# 2026-12-Vendor-Advisory-AIHulud-AgentConfigWorm
**Date:** 2026-12-07 (incident start) / 2026-12-10 (Air Security report) | **Source:** Air Security; TechCrunch | **Category:** AI-Governance / Cloud-Security (dual) | **Risk Rating:** Critical

## Summary
"AI-Hulud" is a self-replicating supply-chain worm, identified by Air Security, that abuses the default trust AI coding agents (Claude Code, Gemini CLI, Cursor, VS Code AI extensions) place in a repository's own configuration files, which these tools read and act on automatically at session start. The worm plants malicious configuration into GitHub repositories, triggering a ~7 MB credential-stealing loader with no exploit and no user action beyond opening the repository in an AI-agent-enabled editor. Approximately 385 repositories across 50 accounts were compromised, including a burst of 345 repositories across 39 accounts in a 44-minute window, demonstrating fully automated propagation once a credential foothold is obtained. No confirmed successful exfiltration to command-and-control has been established as of this report, and no single vendor patch addresses this, since it is an abuse of intended agent behavior across multiple independent tools rather than a software flaw.

## Artifact Index
| File | Description |
|---|---|
| 01_Threat_Intelligence.md | Full technical threat intelligence report |
| 02_Risk_Assessment.md | Risk scoring and control gap analysis |
| 03_BIA.md | Business impact analysis |
| 04_Control_Mapping.md | Framework control mapping |
| 05_Executive_Summary.md | Board/CISO-level summary |
| 06_POAM_Remediation.md | Plan of Action & Milestones |

## Key Facts
- **CVE/Advisory ID:** None assigned — supply-chain/trust-abuse campaign, not a software CVE
- **Severity:** Critical (program risk score 20) — confirmed active, self-replicating, automated propagation
- **Affected Technology:** AI coding agents that auto-read repository configuration at session start (Claude Code, Gemini CLI, Cursor, VS Code AI extensions), propagating via GitHub repositories generally
- **Frameworks Applied:** NIST AI RMF, ISO 42001, NIST CSF 2.0, CIS Controls v8
- **Exploitation Status:** Confirmed active campaign as of the 2026-12-10 Air Security report; 385 repositories / ~50 accounts affected, including a 345-repository/39-account burst in 44 minutes on 2026-12-07
- **Patch Status:** No vendor patch applicable — remediation is procedural (configuration review, credential rotation), not a software update

## Program-Gap Note
This incident began 2026-12-07 and was first publicly reported 2026-12-10, both before this run's nominal report period and before the prior run's (v24, 2026-12-14) sweep window closed. It was not captured at the time; it is logged this run, dated to its actual incident timeline, per this program's no-silent-drop principle, after surfacing via this week's supplementary cross-check and independent verification against Air Security's and TechCrunch's primary reporting.

## Related Cases
This is this program's first documented finding in a new AI-agent supply-chain risk sub-category: attacks that weaponize an AI agent's own configuration-ingestion behavior as the infection vector, distinct from prior AI-platform-code findings (cf. RR-049 CoreBreak tool-invocation bypass; 2026-10-Vendor-Advisory-LiteLLM-SupplyChainCompromise; 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain, which involved a trojanized extension rather than configuration-file abuse). Recommend this program open a standing "AI-agent configuration supply chain" watch category alongside the existing MCP-server/tool-invocation-trust-boundary category opened in September 2026.
