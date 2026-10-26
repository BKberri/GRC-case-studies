# Case Study: LiteLLM 1.107.0 Software Supply-Chain Compromise (No CVE Assigned)

**Category:** Cloud-Security | **Date Identified:** 2026-10-22 | **Risk Rating:** Critical

## Overview
On 2026-10-21/22, the release pipeline for LiteLLM — a widely used open-source AI-orchestration/LLM-gateway package — was compromised to distribute a credential-stealing, remote-code-loading payload through official distribution channels. The compromised artifacts (version 1.107.0 on PyPI, plus matching container images and floating registry tags) executed a dual Python startup-hook payload that ran automatically at interpreter startup, regardless of whether the package was ever imported or used. No CVE has been assigned to this incident. Socket's automated scanning flagged the malicious PyPI wheels roughly seven minutes after publication, limiting — but not eliminating — the exposure window.

## Why This Case Was Selected
This case is maintained in both the AI-Governance and Cloud-Security collections because it sits at the intersection of both domains. LiteLLM is not an incidental dependency — it is the orchestration layer many organizations use to route requests across multiple LLM providers, making it part of the core AI infrastructure supply chain. A compromise of its distribution pipeline is therefore a direct hit on AI-platform supply-chain trust, not merely a generic open-source package compromise. The credential stealer's AI-tool-specific targeting (Codex, Claude, Gemini, Cursor credentials) further underscores that threat actors are now treating AI-development credentials as a distinct, valuable asset class worth building dedicated collection modules for. Separately, per secondary reporting this is LiteLLM's second supply-chain compromise within the same year — a recurrence pattern that is itself a governance signal: a single vendor sustaining two supply-chain incidents in one year warrants specific scrutiny of that maintainer's release-pipeline controls before continued reliance in production AI architectures.

## Artifacts in This Bundle
1. [01_Threat_Intelligence.md](01_Threat_Intelligence.md), Compromise technical details, exploitation timeline, framework mapping
2. [02_Risk_Assessment.md](02_Risk_Assessment.md), Likelihood/impact scoring and residual risk analysis
3. [03_BIA.md](03_BIA.md), Business impact analysis across confidentiality/integrity/availability/regulatory/reputational dimensions
4. [04_Control_Mapping.md](04_Control_Mapping.md), NIST CSF 2.0, NIST 800-53, ISO 27001, CIS Controls v8, NIST AI RMF, and ISO 42001 mapping
5. [05_Executive_Summary.md](05_Executive_Summary.md), Plain-English summary for CISO/board audiences
6. [06_POAM_Remediation.md](06_POAM_Remediation.md), Plan of Action & Milestones with specific remediation steps and owners

## Key Sources
- Socket, "LiteLLM PyPI Package and Docker Images Compromised to Steal Cloud and AI Credentials"
- Phoenix Security, "LiteLLM 1.107.0 Supply Chain Compromise (No CVE): Dual Python Startup-Hook Stealer Shipped Through a Hijacked Release Pipeline"
- Help Net Security, "LiteLLM hit by second supply chain attack this year, users urged to rotate credentials"
- SOCRadar, "New LiteLLM Supply Chain Attack Hits PyPI and Docker"
- Kodem Security, "LiteLLM Supply Chain Attack"

---
*Part of the Blaise Kingko GRC Intelligence Program. Updated weekly with current threat intelligence and framework guidance as of the listed date.*
