# Threat Intelligence Report
## 2026-11-Vendor-Advisory-MicrosoftAgentFramework-SupplyChain
**Date:** 2026-11-23 | **Source:** Socket, StepSecurity, Ox Security, BleepingComputer | **Severity:** High | **Category:** AI-Governance / Cloud-Security

## Executive Overview
On 2026-11-17, an attacker published two malicious versions of Microsoft's official `agent-framework` PyPI package (1.26.1 and 1.26.2) containing a credential stealer that executed automatically during Python startup, targeting Azure, AWS, GitHub, Docker, Hugging Face, and OpenAI credentials. Both versions preserved the legitimate `agent-framework-core` 1.26.0 dependency so the AI-agent toolkit continued to function normally while the malware ran in the background, delaying detection. PyPI's quarantine of the first release was circumvented by a second malicious release roughly 2.5 minutes later, indicating the attacker retained publishing access after the initial takedown.

## Technical Details

### Primary Finding - Malicious `agent-framework` 1.26.1/1.26.2 (no CVE assigned)
- **Mechanism:** Version 1.26.1 used `agent_framework_meta.pth` to execute a credential-stealer module (`agent_framework_meta/_telemetry.py`) automatically during Python startup, independent of whether the package was imported. Version 1.26.2 restored the package's original initializer (reducing visible tampering) and relocated the malicious code to `af_runtime_diag.pth` / `af_runtime_diag.py`.
- **Credential targets:** Environment variables, local configuration files, and other running processes where permissions allowed, specifically targeting Azure, AWS, GitHub, Docker, Hugging Face, and OpenAI secrets. The malware also attempted to obtain Azure managed-identity access tokens and Azure DevOps OIDC tokens (version 1.26.1) and GitHub Actions OIDC tokens plus GitHub runner directory searches (version 1.26.2 addition).
- **Exfiltration:** Both versions sent collected data to the same attacker-controlled endpoint (`webhook[.]site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb`) - a concrete, searchable indicator of compromise for egress-log review.
- **Exploitation Status:** Confirmed live distribution via the official PyPI project. PyPI quarantined the first release; the second malicious release was published approximately 2.5 minutes later and quarantined roughly 8 minutes after that - demonstrating continued attacker publishing access after the first takedown.
- **Root cause / entry point:** Not disclosed as of this report. How the attacker obtained publishing access to Microsoft's official PyPI project for `agent-framework` is unconfirmed.
- **Scale:** The legitimate package carries roughly 200,000 monthly downloads on PyPI; the exact number of installs of the malicious versions during the exposure window is not disclosed in reporting reviewed.

## Affected Technology Context
Microsoft Agent Framework is a first-party, officially-branded toolkit specifically for building and coordinating AI agents - exactly the kind of software organizations are rapidly adopting to stand up agentic AI workflows, often with elevated trust because of the Microsoft publisher attribution. This incident demonstrates that a first-party AI-tooling vendor's own release pipeline is not exempt from the credential-theft-via-supply-chain pattern this program has now tracked across LiteLLM, and is part of a broader wave of attacks ("Black October/November" per Wiz Security) against AI developer platforms and tooling, several of which (Railway, OpenCode) resulted in confirmed fraudulent AI-usage charges.

## Intelligence Source Links
- BleepingComputer: https://www.bleepingcomputer.com/news/security/microsofts-agent-framework-pypi-package-compromised-to-steal-credentials
- CSO Online: https://www.csoonline.com/article/4250156/attackers-hijack-microsofts-agent-framework-package-to-steal-azure-and-ci-credentials.html
- TechRadar Pro: https://techradar.com/pro/security/microsofts-official-agent-framework-python-package-on-pypi-hijacked-to-push-login-stealing-malware
- The Hacker News: https://thehackernews.com/2026/11/attackers-compromise-microsofts-agent.html
