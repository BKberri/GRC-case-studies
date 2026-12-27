# POA&M - Plan of Action & Milestones
## 2026-12-Incident-AgenticAI-StateUnemploymentFraud

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Review all self-service workflows allowing changes to payment/banking/contact details for step-up verification gaps | Fraud/Identity Risk Management | High | 2026-12-23 | Open |
| 2 | Add out-of-band confirmation or hold period for banking-detail changes on claims/payment-redirect workflows | Application Engineering / Fraud Risk | High | 2027-01-16 | Open |
| 3 | Recalibrate fraud-detection and SOC alerting thresholds for machine-speed, high-volume automated attack patterns | Detection Engineering / Fraud Analytics | High | 2027-01-09 | Open |
| 4 | Update incident-response playbooks to explicitly address agentic-AI-accelerated attack timelines (cf. RR-177) | Incident Response / Security Engineering | Medium | 2027-01-16 | Open |
| 5 | Monitor for peer-sector reporting on Artex/HexStrike/PentAGI/CyberStrikeAI tooling signatures applicable to our environment | Threat Intelligence | Medium | Ongoing | Open |

**Specific remediation:** Require out-of-band (e.g., SMS/email-confirmed-via-separate-channel) verification or a hold period before any customer- or claimant-initiated change to payment or banking details takes effect, and recalibrate fraud/SOC detection thresholds to flag high-volume, non-human-paced account-update activity rather than relying on thresholds tuned for manual fraud patterns.
