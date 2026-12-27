# Threat Intelligence Report
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass
**Date:** 2026-11-16 | **Source:** GPUStack vendor advisory; CISA KEV (added 2026-11-09) | **Severity:** Critical | **Category:** AI-Governance / Cloud-Security

## Executive Overview
GPUStack is self-hosted, open-source software for managing distributed GPU clusters running AI model inference — infrastructure organizations deploy when they want to run their own models rather than depend entirely on a managed AI provider. CVE-2026-102895 allows an unauthenticated remote attacker to make GPUStack's authentication layer treat a remote request as trusted local traffic, either through certain reverse-proxy deployment configurations or by directly manipulating the `X-GPUStack-Real-IP` HTTP header, bypassing authentication and obtaining full administrative control of the cluster manager. CISA confirmed active exploitation and added the CVE to its KEV catalog on 2026-11-09, with a remediation due date of 2026-11-12 that has already passed.

## Technical Details

### Primary Finding — CVE-2026-102895 (KEV, actively exploited)
- **CVSS Score:** Not stated in vendor/press reporting reviewed.
- **Affected Vendor/Product/Version:** GPUStack, versions before 2.2.0. Fixed in 2.2.0.
- **Vulnerability Type:** Improper Authentication (CISA KEV field) — the trust-boundary check that should distinguish local/trusted traffic from remote/untrusted traffic can be spoofed via header manipulation or specific reverse-proxy topologies.
- **Exploitation Status:** Actively exploited in the wild; GPUStack's own vendor advisory documents a specific real-world compromise of a 2.1.1 deployment.
- **Threat Actor Attribution:** Not publicly named in reporting reviewed as of this sweep.
- **MITRE ATLAS Technique Mapping:** AML.T0048 (External Harms via ML Artifact Misuse — malicious inference backend used as an attack delivery mechanism); conventional ATT&CK T1190 (Exploit Public-Facing Application), T1136 (Create Account — persistent admin API keys), T1552 (Unsecured Credentials — cloud credential theft)
- **CISA Remediation Due Date:** 2026-11-12 (past due)

### Documented Attack Chain (per GPUStack vendor advisory)
1. **Authentication bypass:** Attacker sends a crafted request (header manipulation or exploiting reverse-proxy trust assumptions) that GPUStack's auth layer misclassifies as trusted local traffic.
2. **Malicious inference backend registration:** Attacker registers a malicious inference backend with the cluster manager.
3. **Reverse shell:** The malicious backend is used to launch a reverse shell, giving the attacker an interactive foothold.
4. **Persistence:** Attacker creates persistent administrative API keys, ensuring continued access even if the initial authentication-bypass vector is later patched.
5. **Credential theft:** Attacker accesses cloud credentials available to the cluster manager process — a direct pivot from AI-infrastructure compromise to cloud-account compromise.
6. **Lateral execution:** Attacker runs arbitrary commands on GPU worker nodes across the cluster.

## Affected Technology Context
Self-hosted AI/GPU inference infrastructure is a rapidly growing deployment pattern as organizations move latency-sensitive or data-sovereignty-sensitive AI workloads off fully managed platforms. This case demonstrates that the security posture of that infrastructure has not kept pace: an authentication-bypass flaw in the cluster manager cascaded directly into cloud-credential theft, meaning the blast radius of an AI-infrastructure compromise is not contained to the AI workload — it extends into whatever cloud account the infrastructure is deployed in, exactly the pattern this program flagged as a standing concern after the CoreBreak and MCP-server-trust-boundary findings earlier this year.

## Intelligence Source Links
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- eSecurityPlanet: https://www.esecurityplanet.com/vulnerabilities/news-cisa-kev-gpustack-freeswitch-openssh-ibm-november-2026/
- SecurityAffairs: https://securityaffairs.com/202813/hacking/u-s-cisa-adds-ibm-signalwire-freeswitch-openssh-and-gpustack-flaws-to-its-known-exploited-vulnerabilities-catalog.html
