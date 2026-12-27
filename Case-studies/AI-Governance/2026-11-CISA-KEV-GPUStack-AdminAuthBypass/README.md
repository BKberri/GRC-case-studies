# 2026-11-CISA-KEV-GPUStack-AdminAuthBypass
**Date:** 2026-11-16 | **Source:** CISA KEV / GPUStack vendor advisory | **Category:** AI-Governance (dual: Cloud-Security) | **Risk Rating:** Critical

## Summary
GPUStack is an open-source GPU cluster manager used to run and orchestrate AI model inference workloads across distributed GPU resources — the kind of self-hosted AI infrastructure organizations stand up to run their own LLM/inference workloads rather than relying solely on a managed AI platform. CVE-2026-102895 is a critical authentication-bypass flaw (CWE: Improper Authentication) affecting GPUStack versions before 2.2.0: under certain reverse-proxy configurations, or through manipulation of the `X-GPUStack-Real-IP` header, a remote request can be made to appear as trusted local traffic, giving an unauthenticated attacker full administrative access to the cluster manager. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-11-09 with a remediation due date of 2026-11-12 (already past at time of this report). The GPUStack vendor has documented a real-world attack against a 2.1.1 deployment in which the attacker used malicious inference backends to launch reverse shells, created persistent administrative API keys for standing access, accessed cloud credentials available to the cluster manager, and ran arbitrary commands on worker nodes — a complete compromise chain from authentication bypass to cloud-credential theft and remote code execution.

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
- **CVE/Advisory ID:** CVE-2026-102895 (CISA KEV)
- **CVSS Score:** Not stated in vendor/press reporting reviewed as of this report.
- **Affected Technology:** GPUStack (open-source GPU cluster manager for AI inference workloads), versions before 2.2.0. Fixed in 2.2.0.
- **Frameworks Applied:** NIST AI RMF, ISO 42001, NIST CSF 2.0, NIST 800-53 Rev 5, CIS Controls v8, MITRE ATLAS
- **Exploitation Status:** Actively exploited in the wild (CISA KEV, added 2026-11-09); vendor has documented a specific real-world attack against a 2.1.1 deployment.
- **CISA Remediation Due Date:** 2026-11-12 (past due as of this report — treat as emergency backlog item for any unpatched deployment)
- **Ransomware campaign use:** Not confirmed either way in reporting reviewed.

## Related Cases
This is the program's first finding specific to a self-hosted GPU/inference cluster manager, extending a recurring pattern this program has tracked since mid-2026 of AI-agent and AI-infrastructure platforms exposing cloud credentials and granting attacker-controlled persistent access once a trust-boundary or authentication control fails (see `2026-09-AWS-Bulletin-MCP-Server-InputValidation`, `2026-08-AWS-Bulletin-CoreBreak-AgentToolInvocationBypass`, and `2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass`). Dual-logged to Cloud-Security because the confirmed attack chain included direct theft of cloud credentials accessible to the cluster manager, not merely compromise of the AI workload itself.
