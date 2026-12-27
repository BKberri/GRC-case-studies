# 2026-11-CISA-Advisory-IndustrialRefrigeration-ColdChain
**Date:** 2026-11-05 | **Source:** CISA/FBI Joint Advisory | **Category:** IT-OT-Threats | **Risk Rating:** Critical

## Summary
CISA and the FBI issued a joint advisory warning that a threat actor has been conducting a coordinated intrusion campaign against internet-exposed industrial refrigeration and cold-chain control systems across multiple countries, targeting the operational technology (OT) controllers that regulate temperature, compressors, and defrost cycles in commercial and food-industry cold storage facilities. The campaign exploits weak or default remote-access credentials and unsegmented OT networks to gain direct control of refrigeration setpoints, with the potential to spoil stored food and pharmaceutical products or create unsafe ammonia/refrigerant conditions. The advisory confirms victims in multiple countries and recommends immediate network segmentation, credential rotation, and remote-access hardening for any organization operating internet-reachable industrial refrigeration controls.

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
- **Advisory ID:** Joint CISA/FBI Cybersecurity Advisory, industrial refrigeration/cold-chain OT intrusion campaign
- **Date Published:** 2026-11-05
- **Affected Technology:** Internet-exposed industrial refrigeration and cold-chain OT controllers (commercial/food-industry cold storage, multiple vendors)
- **Frameworks Applied:** NIST CSF 2.0, NIST SP 800-82 (via NIST SP 800-53 OT overlay), IEC 62443, ISO/IEC 27001:2022
- **Exploitation Status:** Active, multi-country intrusion campaign; confirmed victims across several countries
- **Primary Attack Vector:** Weak/default remote-access credentials on unsegmented OT networks

## Related Cases
Part of a broader pattern this program has tracked of attackers pivoting from IT-style credential attacks directly into OT/ICS environments; relevant alongside prior IT-OT-Threats category entries covering internet-exposed industrial control systems.
