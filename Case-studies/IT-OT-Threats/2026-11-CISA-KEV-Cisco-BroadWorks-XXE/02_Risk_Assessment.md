# Risk Assessment
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV confirms exploitation; Malbear Labs documents a live campaign against this exact flaw |
| Impact | 5 — Full system compromise / data breach | System identity private key + 6 credential sets recovered; blast radius extends to 13 downstream tenant organizations |
| Risk Score | 25 | Likelihood (5) × Impact (5) |
| Risk Rating | **Critical** | 20–25 band |

## Control Gap Analysis
- **Input validation / XML parser hardening:** Failed — external entity resolution was left enabled by default on the OCI XML Parser, the root architectural defect.
- **Network exposure of provisioning interfaces:** Failed at the observed target — the BroadWorks Provisioning Server was reachable via an unauthenticated directory listing, compounding the XXE flaw by removing a network-segmentation layer that should have limited who could reach the parser at all.
- **Credential storage / key management:** Failed — the system identity private key and multiple SSL credential sets were recoverable from the host once the parser was exploited, indicating secrets were accessible to the parser process rather than isolated in a hardware security module or secrets vault.
- **Detection:** Unknown/likely weak — CISA's KEV addition and Malbear's independent discovery suggest the compromise was not caught by the operator's own monitoring before third-party research surfaced it.

## Residual Risk
Residual risk remains **High** even after patching, because any downstream tenant whose credentials were already exfiltrated before remediation remains exposed until all recovered keys and SSL credential sets are rotated and reissued — patching the XXE flaw itself does not revoke already-stolen material.
