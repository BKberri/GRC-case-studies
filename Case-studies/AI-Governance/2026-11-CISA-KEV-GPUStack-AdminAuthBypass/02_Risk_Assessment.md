# Risk Assessment
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV confirms exploitation; vendor documents a specific real-world attack on a 2.1.1 deployment |
| Impact | 5 — Full system compromise / data breach | Full admin takeover, persistent backdoor API keys, cloud credential theft, and arbitrary command execution on worker nodes |
| Risk Score | 25 | Likelihood (5) × Impact (5) |
| Risk Rating | **Critical** | 20–25 band |

## Control Gap Analysis
- **Trust-boundary / authentication design:** Failed — the cluster manager's distinction between "trusted local" and "untrusted remote" traffic can be spoofed via a client-controlled HTTP header or specific reverse-proxy topology, a fundamentally unreliable trust model.
- **Least privilege for cloud credentials:** Failed — cloud credentials were reachable by the cluster-manager process itself, meaning any process-level compromise is equivalent to a cloud-credential compromise. Credentials should be scoped and isolated so that cluster-manager compromise does not automatically yield cloud-account access.
- **API key issuance controls:** Failed — the attacker was able to create persistent administrative API keys without any secondary approval or anomaly-detection trigger.
- **Detection:** Weak — the compromise was documented by the vendor rather than caught via the deploying organization's own monitoring in the case cited.

## Residual Risk
Residual risk remains **High** post-patch for any organization that cannot confirm whether persistent admin API keys were already created before patching — those keys are not automatically invalidated by a version upgrade and must be explicitly audited and revoked.
