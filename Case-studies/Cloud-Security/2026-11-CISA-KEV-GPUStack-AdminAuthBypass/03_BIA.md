# Business Impact Analysis
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass

## Illustrative Scenario
An organization running self-hosted GPUStack (pre-2.2.0) to serve internal or customer-facing AI inference workloads, with the cluster manager deployed in a cloud account holding IAM credentials for broader infrastructure access.

## Business Impact Dimensions

| Dimension | Impact | Rationale |
|---|---|---|
| **Confidentiality** | Severe | Cloud credentials accessible to the cluster manager are directly exposed; any data those credentials can reach is at risk |
| **Integrity** | Severe | Full administrative control of the cluster manager means model outputs, inference routing, and worker-node behavior can all be manipulated |
| **Availability** | High | Attacker-run commands on worker nodes can disrupt or disable inference services entirely |
| **Regulatory** | High | If the inference workloads process regulated data (PII, PHI, financial data), cloud-credential theft constitutes a reportable incident pathway |
| **Reputational** | High | AI-infrastructure compromise leading to cloud-account pivot is a visible, boardroom-relevant failure mode as AI adoption accelerates |
| **Financial** | High | Incident response, forced credential rotation across the affected cloud account, and potential downstream cost of any data or compute resources consumed by the attacker (e.g., cryptomining or further attack infrastructure on stolen compute) |

## Maximum Tolerable Downtime (MTD)
2–4 hours for the cluster manager itself (patch and credential rotation); the broader cloud account blast radius may require a much longer forensic and rotation window depending on what the exposed credentials could reach.

## Recovery Priority
1. Upgrade GPUStack to 2.2.0 or later immediately.
2. Audit for persistent administrative API keys created outside of known-good change records; revoke any unrecognized keys.
3. Rotate all cloud credentials reachable by the cluster-manager process, treating them as compromised regardless of whether exploitation is confirmed locally.
4. Review reverse-proxy configuration and remove reliance on client-supplied headers (e.g., `X-GPUStack-Real-IP`) for trust decisions.
