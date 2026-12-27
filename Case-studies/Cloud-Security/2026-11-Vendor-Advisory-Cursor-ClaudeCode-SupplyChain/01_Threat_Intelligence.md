# Threat Intelligence Report
## 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain
**Date:** 2026-11-23 | **Source:** Cursor incident report; BleepingComputer | **Severity:** High | **Category:** AI-Governance / Cloud-Security

## Executive Overview
A chain of compromises beginning with a leaked access key at third-party AI provider Fireworks AI ultimately let attackers distribute a trojanized version of Anthropic's Claude Code extension through Cursor's marketplace on 2026-10-29, exposing up to 5,000 developers to an SSH-backdoor payload. Cursor publicly confirmed the full incident on 2026-11-14.

## Technical Details

### Primary Finding - Multi-stage AI-tooling supply-chain compromise (no CVE assigned)
- **Initial access:** Attackers obtained an access key stored on Fireworks AI, a third-party provider Cursor used for AI model training and inference.
- **Stage 1 - data theft:** The stolen key let attackers copy data from a read-only storage bucket Cursor used to share information with Fireworks, containing historical AI coding-agent traces (mostly 2025) from users who had not enabled Privacy Mode. Some traces contained unredacted API credentials.
- **Stage 2 - lateral movement:** The exposed credentials from those traces let attackers access additional internal Cursor SaaS tools, stealing archived source-code repositories (some with business contact information), customer support data and email conversations, product-usage metrics, AI coding-agent conversation summaries, and credentials customers had previously shared with Cursor support.
- **Stage 3 - marketplace compromise:** Attackers obtained a credential that allowed publishing extensions to Cursor's VS Code marketplace, and on 2026-10-29 used it to place malicious, unauthorized copies of Anthropic's Claude Code extension (versions 2.1.312 and 2.1.313) directly onto the cache serving Cursor's marketplace. Anthropic's legitimate extension and the separate Open VSX registry were not compromised.
- **Payload:** The trojanized extension executed malicious JavaScript attempting to install persistent SSH backdoors - collecting system information, installing an attacker-controlled SSH key, enabling SSH access, and configuring persistence. Security researchers identified coding errors likely preventing the backdoor from functioning on many Windows and macOS systems where SSH was not already enabled.
- **Scope:** The malicious extension was available approximately 11 hours before removal. Cursor estimates up to 5,000 users who requested the affected versions during that window may have received the malicious build. Fewer than 0.05% of all Cursor users had coding-agent traces exposed; fewer than 0.01% had API credentials compromised.
- **Detection and response:** Cursor's monitoring detected the unauthorized activity, leading to revocation of the Fireworks access key, credential rotation, temporary shutdown of some internal/product services, rebuilding of the extension marketplace, and redeployment of production infrastructure.
- **Exploitation Status:** Confirmed; publicly disclosed in full by Cursor on 2026-11-14.

## Affected Technology Context
This incident is cited by security researchers (Wiz) as part of a broader "Black October/November" wave of attacks against AI developer platforms and tooling - also affecting Railway (resulting in ~$740,000 in fraudulent AI charges), Northflank, Lightning AI, OpenCode, Warp, and Fireworks AI itself (which separately exposed Notion customer AI chat transcripts). The pattern across this wave: AI developer-tooling credentials and conversation logs, often assumed to be low-sensitivity operational data, are proving to be a high-value and under-protected target, and a compromise at one provider in this interconnected AI-tooling ecosystem can cascade into brand-impersonating malware distribution by an entirely different, trusted vendor.

## Intelligence Source Links
- BleepingComputer: https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/
- BleepingComputer (malicious extension technical detail): https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/
- SecurityWeek: https://securityweek.com/cursor-supply-chain-attack-started-at-fireworks
- Dark Reading: https://darkreading.com/application-security/cursor-malicious-claude-code-extension-third-party-breach
- Wiz Research ("Black October"): https://www.wiz.io/blog/black-october-for-ai-developer-platforms
