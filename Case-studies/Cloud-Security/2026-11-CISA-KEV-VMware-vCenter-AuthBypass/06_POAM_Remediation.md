# POA&M - Plan of Action & Milestones
## 2026-11-CISA-KEV-VMware-vCenter-AuthBypass

| # | Action | Owner | Priority | Target Date | Status |
|---|---|---|---|---|---|
| 1 | Apply VMSA-2026-0009 patch to all vCenter Server instances as an emergency, out-of-cycle change | Virtualization/Cloud Infrastructure Owner | Critical | 2026-11-25 | Open |
| 2 | Review vCenter authentication/audit logs for anomalous access prior to patch application, focused on ARMORY CASTLE/UNC5221 post-compromise indicators | Security Engineering / Threat Intel | Critical | 2026-11-25 | Open |
| 3 | Confirm network segmentation of vCenter management interfaces away from general-purpose network access | Network Security | High | 2026-11-30 | Open |
| 4 | Extend patch review to VMware Cloud Foundation/SDDC Manager and VMware Tools instances in the same advisory cycle | Virtualization/Cloud Infrastructure Owner | High | 2026-12-02 | Open |
| 5 | Add detection content for ARMORY CASTLE/UNC5221 TTPs to SOC monitoring, cross-referencing the BeyondTrust case's indicators | Detection Engineering / SOC | Medium | 2026-12-10 | Open |

**Specific remediation:** Apply the VMSA-2026-0009 patch to every vCenter Server instance immediately; there is no interim workaround, so compensating network isolation of the management interface is the only available stop-gap while the emergency patch window is scheduled.
