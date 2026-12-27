# Executive Summary
## 2026-11-CISA-KEV-GPUStack-AdminAuthBypass

**Bottom line:** A critical flaw in GPUStack, open-source software organizations use to run their own AI inference infrastructure, lets an outside attacker skip login entirely and take full administrative control. The vendor documented a real attack that went further: stolen cloud credentials and commands run across the compute cluster. The federal patch deadline, November 12, has already passed.

**What happened:** An attacker can trick GPUStack into treating an outside request as if it came from inside the network. Once in, the documented attack created hidden administrative access, stole cloud account credentials the software could reach, and ran commands on the underlying compute resources.

**Why it matters:** Compromising "just the AI infrastructure" does not stay contained to the AI workload. It is a direct path into whatever cloud account that infrastructure runs in. Any organization running self-hosted AI or GPU inference infrastructure should treat this as a critical cloud-IAM event, not an AI tooling footnote.

**What we're doing:** Calling this a Top 3 risk this week and recommending an immediate audit of any self-hosted AI/GPU infrastructure for version status and credential scoping.

**Recommended action:** Confirm GPUStack version status within 24 hours. Any instance running a vulnerable version means every cloud credential it could reach gets rotated, whether or not local signs of compromise turn up.
