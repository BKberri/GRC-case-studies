# 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain
**Date:** 2026-11-23 | **Source:** Direct vendor-ecosystem incident report (Socket, StepSecurity, Ox Security); no CVE assigned upstream | **Category:** AI-Governance (dual: Cloud-Security) | **Risk Rating:** High

## Summary
Microsoft Agent Framework is Microsoft's official open-source Python toolkit for building and orchestrating AI agents, with roughly 200,000 monthly downloads on PyPI. On 2026-11-17, an attacker published two malicious versions (1.26.1 and 1.26.2) of the official `agent-framework` package directly to PyPI under Microsoft's own project. Both versions ran a credential-stealing payload automatically at Python startup - even when the package was never imported - while the legitimate `agent-framework-core` dependency kept the framework functioning normally to avoid detection. The malware harvested secrets targeting Azure, AWS, GitHub, Docker, Hugging Face, and OpenAI, and specifically attempted to obtain Azure managed-identity access tokens, Azure DevOps OIDC tokens, and GitHub Actions OIDC tokens - a credential-theft campaign purpose-built against the CI/CD and cloud-identity surface that AI-agent developers operate in. PyPI quarantined the first malicious release, but the attacker republished a second malicious version roughly 2.5 minutes later, indicating continued publishing access after the initial takedown. How the attacker obtained publishing access to Microsoft's official PyPI project is not yet disclosed.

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
- **CVE/Advisory ID:** None assigned upstream as of this report; tracked via vendor-ecosystem incident reporting (Socket, StepSecurity, Ox Security, Microsoft).
- **CVSS Score:** Not applicable (software-supply-chain compromise, not a product vulnerability).
- **Affected Technology:** `agent-framework` package on PyPI, versions 1.26.1 and 1.26.2 (malicious). Safe release: 1.26.0. Not a flaw in the AI agent logic itself - a compromise of the package-publishing pipeline.
- **Frameworks Applied:** NIST AI RMF, ISO 42001, NIST CSF 2.0, NIST 800-53 Rev 5, CIS Controls v8
- **Exploitation Status:** Confirmed - malicious versions were live on PyPI for a window on 2026-11-17 before both were quarantined (the first after some period, the second roughly 8 minutes after republication).
- **Scope:** Exact download/install count of the malicious versions not disclosed as of this report; the legitimate package's ~200,000 monthly download volume establishes the scale of the installed base at risk during the exposure window.
- **Exfiltration endpoint:** A single attacker-controlled webhook.site endpoint was used by both malicious versions, per Ox Security/Socket analysis - a concrete indicator organizations can search for in egress logs.

## Related Cases
This is the second time in six weeks this program has logged a credential-stealing compromise of an official AI-tooling package's release pipeline, following the LiteLLM release-pipeline supply-chain compromise (`2026-10-Vendor-Advisory-LiteLLM-SupplyChainCompromise`). Unlike LiteLLM (a widely-used but third-party open-source project), this incident compromised a first-party Microsoft-published package specifically built for AI agent orchestration, meaning organizations may have extended a baseline trust assumption to this package that this incident shows was not warranted. Security researchers have grouped this incident with a broader wave of credential-theft attacks against AI developer platforms and tooling (Railway, Northflank, Lightning AI, OpenCode, Warp, Fireworks AI) that researchers are calling "Black October/November" - see the companion Cursor/Claude Code extension case logged this same period (`2026-11-Vendor-Advisory-Cursor-ClaudeCode-SupplyChain`), which traces to the same broader wave via a Fireworks AI credential leak.
