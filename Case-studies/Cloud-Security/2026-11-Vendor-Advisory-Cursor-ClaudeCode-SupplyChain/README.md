# 2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain
**Date:** 2026-11-23 | **Source:** Cursor incident report; BleepingComputer; no CVE assigned | **Category:** AI-Governance (dual: Cloud-Security) | **Risk Rating:** High

## Summary
Cursor, an AI-powered code editor built on VS Code, confirmed a security breach that began with a stolen access key at Fireworks AI, a third-party AI inference provider Cursor used for model training and inference. Attackers used the stolen key to copy data from a read-only storage bucket containing historical AI coding-agent traces (mostly from 2025) belonging to users who had not enabled Privacy Mode. Some of those traces contained unredacted API credentials, which the attacker then used to access additional internal Cursor systems and steal customer-support data, source-code repository metadata, and credentials customers had previously shared with support. Critically, the attacker also obtained a credential that let them publish extensions to Cursor's marketplace, and on 2026-10-29 used it to place two malicious, backdoored versions of Anthropic's official Claude Code extension directly into the marketplace's serving cache. The trojanized versions were live for approximately 11 hours and may have reached up to 5,000 developers; the malware attempted to install persistent SSH backdoors, though coding errors likely prevented it from working on many systems. Anthropic's legitimate extension and the Open VSX registry were not compromised. Cursor disclosed the full incident on 2026-11-14 (press coverage continued through this reporting week).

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
- **CVE/Advisory ID:** None assigned; tracked via Cursor's own incident report and independent security-press confirmation.
- **CVSS Score:** Not applicable (multi-stage supply-chain/data-breach incident, not a discrete product vulnerability).
- **Affected Technology:** Cursor IDE marketplace distribution pipeline; a third-party (Fireworks AI) credential leak was the initial access vector. Affected artifact: trojanized Claude Code extension versions 2.1.312 and 2.1.313, distributed via Cursor's marketplace cache only (not Anthropic's own extension or the Open VSX registry).
- **Frameworks Applied:** NIST AI RMF, ISO 42001, NIST CSF 2.0, NIST 800-53 Rev 5, CIS Controls v8
- **Exploitation Status:** Confirmed. Fewer than 0.05% of Cursor users had coding-agent traces exposed; fewer than 0.01% had API credentials compromised. The trojanized extension was live approximately 11 hours (2026-10-29) and may have reached up to 5,000 developers who requested affected versions during that window.
- **Timeline note:** The underlying breach and the malicious-extension distribution both occurred on 2026-10-29, inside an earlier program reporting window; Cursor's full incident report was not published until 2026-11-14, with continued press coverage into this reporting period. Logged this period per this program's no-silent-drop practice, dated to the public-disclosure/new-information date rather than backdated to the October incident date.
- **Broader context:** Security researchers (Wiz) have grouped this incident with a wave of "Black October/November" attacks against AI developer platforms, including Railway, Northflank, Lightning AI, OpenCode, Warp, and Fireworks AI itself (which separately disclosed exposing Notion customer AI chat transcripts).

## Related Cases
This is the program's second AI-developer-tooling supply-chain compromise logged this period, alongside the first-party Microsoft `agent-framework` PyPI credential-stealer case (`2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain`), and extends the pattern first logged with LiteLLM's release-pipeline compromise (`2026-10-Vendor-Advisory-LiteLLM-SupplyChainCompromise`). This case is distinct in mechanism: a fourth-party dependency (Fireworks AI) leak cascaded into a marketplace-distribution compromise of a different vendor's (Anthropic's) extension, illustrating that AI-tooling supply-chain risk now extends across vendor boundaries - a compromise at one AI infrastructure provider can be weaponized to distribute malware carrying a different, trusted brand's name.
