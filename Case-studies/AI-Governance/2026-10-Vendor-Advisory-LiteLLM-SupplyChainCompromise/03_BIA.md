# Business Impact Analysis: LiteLLM 1.107.0 Software Supply-Chain Compromise

## 1. Affected Business Function
Any business function relying on LiteLLM as an AI-orchestration/LLM-gateway layer — including AI product engineering, platform/infrastructure teams maintaining CI/CD pipelines that install LiteLLM, and any team whose developer workstations or build agents installed the compromised PyPI wheels or container images. Because the payload executed at Python interpreter startup independent of actual use of the package, the affected population extends beyond direct LiteLLM users to any environment where the compromised artifact was merely installed (e.g., as a transitive dependency, or pulled via a floating container tag).

## 2. Impact Categories

| Category | Impact |
|---|---|
| Confidentiality | Severe — 16 categories of credentials (cloud, developer/source-control, AI-tool, browser, proxy database) subject to automated harvesting and encrypted exfiltration to an external endpoint |
| Integrity | High — an active remote code-loading capability (dormant at time of examination) could have modified running systems or injected further malicious code with no signature verification |
| Availability | Low-to-Moderate direct impact — the payload's primary function was data theft and code-loading capability, not denial of service; indirect availability impact arises from the incident-response need to isolate and rebuild affected hosts/containers |
| Regulatory | Moderate-to-High — depending on jurisdiction and data classes accessible via exposed credentials (e.g., cloud environments holding regulated data), unauthorized credential exposure and potential downstream access may trigger breach-notification obligations |
| Reputational | Moderate-to-High for the maintainer organization (compounded by this being its second supply-chain compromise this year); Low-to-Moderate for downstream consuming organizations, contingent on whether exploitation of harvested credentials is confirmed |

## 3. Recovery Time/Point Objectives (Illustrative)
- **RTO (affected build/runtime environments):** 24–72 hours to isolate, audit, and rebuild from a reviewed, pinned artifact, assuming credential rotation can proceed in parallel.
- **RPO:** Not directly applicable (this is a credential-exposure/code-integrity event, not a data-loss event) — the relevant recovery point is "last known-good, verified-clean build" rather than a data restore point.
- **Credential rotation objective:** All potentially-exposed credential categories rotated within 48 hours of confirming an environment executed the compromised artifact, given that an unrotated credential remains usable by an attacker indefinitely.

## 4. Dependency Mapping
LiteLLM functions as a dependency hub: it is consumed directly by applications that route LLM requests through it, indirectly by any CI/CD pipeline or container build that installs it (including via floating tags that update without a version bump), and transitively by any package that lists it as a dependency. Downstream dependencies at risk include every credential class the stealer targeted — meaning the practical dependency graph for this incident extends to cloud provider accounts, source-control platforms, AI coding tool accounts, and any system reachable using exposed browser-stored credentials.

## 5. Criticality Determination
This incident is rated **Critical** for any organization confirmed to have installed the affected artifact in an environment with access to production cloud credentials, source-control write access, or AI-tool accounts with elevated permissions. It is rated **High** for organizations that installed the artifact only in isolated, low-privilege, or sandboxed environments with no credential exposure. The determining factor is not whether LiteLLM was actively used, but whether Python was ever executed against an environment containing the compromised files.
