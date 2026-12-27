# 2026-11-CISA-KEV-VMware-vCenter-AuthBypass
**Date:** 2026-11-23 | **Source:** Broadcom VMSA-2026-0009; CISA KEV (added 2026-11-20) | **Category:** Cloud-Security | **Risk Rating:** Critical

## Summary
VMware vCenter Server is the central management plane for VMware virtualized/private-cloud environments — the single console that controls every ESXi host, virtual machine, and storage/network policy in a vSphere estate. CVE-2026-123890 is a critical authentication-bypass-using-an-alternate-path-or-channel vulnerability (CVSS 9.8) that lets a remote, unauthenticated attacker with network access to vCenter bypass authentication entirely. Broadcom published VMSA-2026-0009 with a patch and no workaround. CISA added the CVE to its Known Exploited Vulnerabilities catalog on 2026-11-20, confirming active exploitation; public reporting attributes exploitation activity to the same China-nexus actor cluster Mandiant tracks as ARMORY CASTLE (overlapping with UNC5221), the actor this program previously logged compromising BeyondTrust Remote Support (2026-10-19 bundle). Because vCenter is the administrative root of a virtualization estate, a successful compromise does not stay contained to one VM — it is a path to every workload vCenter manages.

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
- **CVE/Advisory ID:** CVE-2026-123890 (VMSA-2026-0009; CISA KEV)
- **CVSS Score:** 9.8 (Critical)
- **Affected Technology:** VMware vCenter Server (Broadcom). No listed workaround; patch via VMSA-2026-0009. VMware Cloud Foundation / SDDC Manager and VMware Tools also received related fixes in the same advisory cycle.
- **Frameworks Applied:** NIST CSF 2.0, NIST 800-53 Rev 5, ISO 27001, CIS Controls v8
- **Exploitation Status:** Actively exploited in the wild; CISA KEV-listed 2026-11-20. Public reporting links exploitation activity to the ARMORY CASTLE / UNC5221 China-nexus actor cluster.
- **CISA Remediation Due Date:** Confirm against the live CISA KEV catalog entry at time of remediation planning (not independently confirmed in secondary reporting reviewed for this report).
- **Vendor workaround:** None. Patch is the only remediation path per Broadcom's advisory.

## Related Cases
ARMORY CASTLE / UNC5221 is the same actor cluster this program attributed to the BeyondTrust Remote Support authentication-bypass case (`IT-OT-Threats/2026-10-CISA-KEV-BeyondTrust-RemoteSupport-AuthBypass`), making this the second confirmed campaign by this actor logged by this program in six weeks — both targeting authentication-bypass flaws in infrastructure-management planes (remote-support tooling, then virtualization management). This is also this program's first VMware vCenter finding; vCenter's role as the single administrative control point for an entire virtualization estate places it in the same "infrastructure control-plane compromise" category as the Cisco ISE and Citrix NetScaler findings logged earlier this year.
