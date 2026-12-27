# Executive Summary
## 2026-11-CISA-KEV-VMware-vCenter-AuthBypass

**Bottom line:** A critical flaw (CVSS 9.8) in VMware vCenter — the single console that controls an entire virtualized environment — lets an outside attacker skip login entirely. There is no workaround. The federal government has confirmed active exploitation, and public reporting links the activity to the same Chinese state-linked hacking group this program flagged compromising a remote-support platform six weeks ago.

**What happened:** An unauthenticated attacker with network access to vCenter can bypass authentication outright and gain administrative control of the virtualization management plane.

**Why it matters:** vCenter is the administrative root of a virtualized data center. Compromising it is not compromising one system — it is compromising every virtual machine, every storage policy, and every network configuration that vCenter manages, all at once. This is the second time in six weeks this program has logged an infrastructure-control-plane compromise tied to the same nation-state actor cluster.

**What we're doing:** Treating this as a Top 3 risk this week. Any organization running vSphere should confirm vCenter's patch and network-exposure status within 24 hours, not on the next routine maintenance cycle.

**Recommended action:** Apply Broadcom's VMSA-2026-0009 patch as an emergency change. Before patching, review vCenter audit logs for signs of prior compromise, since a patch alone does not remove an attacker who already obtained administrative access.
