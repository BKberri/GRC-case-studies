# Threat Intelligence Report
## Coordinated Intrusion Campaign Against Industrial Refrigeration and Cold-Chain OT Systems

**Case ID:** 2026-11-CISA-Advisory-IndustrialRefrigeration-ColdChain
**Date Identified:** 2026-11-05 (joint CISA/FBI advisory publication date)
**Classification:** Critical, Active Multi-Country OT Intrusion Campaign

---

## 1. Advisory Summary

| Field | Detail |
|---|---|
| Advisory Source | Joint CISA/FBI Cybersecurity Advisory |
| Publication Date | 2026-11-05 |
| Target Sector | Food and beverage / cold-chain logistics; commercial and industrial refrigeration operators |
| Affected Technology | Internet-exposed industrial refrigeration and cold-storage OT controllers across multiple vendors |
| Attack Vector | Weak, default, or reused remote-access credentials; unsegmented or flat OT networks bridging IT and control-system environments |
| Exploitation Status | Active; confirmed intrusions against victims in multiple countries |
| Potential Consequence | Manipulation of temperature setpoints, compressor cycling, and defrost schedules, with downstream food-safety, pharmaceutical cold-chain, and refrigerant-safety implications |

## 2. Technical Description

The campaign targets industrial refrigeration and cold-chain control systems that are directly reachable from the internet, typically through remote-access services (VPN, remote desktop, or vendor-supplied remote monitoring portals) secured only by weak, default, or previously-breached credentials. Once inside, the threat actor can directly manipulate OT setpoints: raising storage temperatures above safe thresholds, disabling alarms, or disrupting compressor and defrost cycling. Because many of these environments were historically designed as isolated OT networks and have since been connected to corporate IT networks or the internet for remote monitoring convenience, network segmentation controls are frequently absent or incomplete, allowing lateral movement from an initial IT-style credential compromise directly into safety-relevant OT functions.

## 3. Attack Chain

1. The threat actor scans for internet-exposed remote-access services associated with industrial refrigeration and cold-chain control platforms.
2. Initial access is obtained using weak, default, or credential-stuffed login credentials, since many of these systems were deployed with minimal authentication hardening.
3. Once authenticated, the attacker pivots from the remote-access layer into the OT control plane, which in victim environments was insufficiently segmented from the access point.
4. The attacker manipulates temperature setpoints, disables alarming, or alters compressor/defrost cycling, with the potential to spoil stored goods or create unsafe refrigerant conditions, and may use the foothold for further lateral movement or extortion.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.AA-01/PR.AA-05 (identity and remote-access management), PR.IR-01 (network segmentation), DE.CM-01 (OT network monitoring)
- **IEC 62443:** SR 1.1/1.2 (identification and authentication control for OT), SR 3.1 (communication integrity), zone and conduit segmentation principles (the advisory's core recommended mitigation)
- **NIST SP 800-53 Rev 5:** AC-2/IA-5 (account and credential management), SC-7 (boundary protection/segmentation), AU-6 (audit review for anomalous OT commands)
- **ISO/IEC 27001:2022:** A.8.22 (segregation of networks), A.5.17 (authentication information)

## 5. Recommended Immediate Action

Organizations operating internet-reachable industrial refrigeration or cold-chain OT systems should immediately inventory all remote-access points into those environments, enforce strong unique credentials and multi-factor authentication wherever the platform supports it, and implement or verify network segmentation between IT and OT networks so that a compromised remote-access credential cannot directly reach safety-relevant control functions. Alarm and setpoint-change logging should be reviewed for anomalous activity, and any default vendor credentials still in use should be rotated immediately.

**Risk Rating: Critical**

---
*Sources: CISA/FBI Joint Cybersecurity Advisory, industrial refrigeration and cold-chain OT intrusion campaign (2026-11-05); supporting reporting via industrial-security and OT-security trade press.*
