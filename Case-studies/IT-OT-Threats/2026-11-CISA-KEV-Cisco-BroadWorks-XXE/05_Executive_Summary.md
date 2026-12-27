# Executive Summary
## 2026-11-CISA-KEV-Cisco-BroadWorks-XXE

**Bottom line:** Attackers stole a telecom provider's core identity credentials through a flaw in Cisco BroadWorks, the platform that provider uses to run hosted voice and messaging for its customers. Thirteen downstream customer organizations are now exposed to impersonation risk through no fault of their own. The federal patch deadline is November 24, 2026.

**What happened:** A flaw in BroadWorks let an unauthenticated attacker pull sensitive configuration data straight off the server. The attacker walked away with the system's identity private key and six credential sets. CISA confirmed active exploitation and a security research firm separately traced the attack to a threat actor using a jailbroken AI model to automate it.

**Why it matters:** This is a third-party risk problem as much as a vulnerability problem. The breached organization is not the one that feels the pain. Any enterprise using a managed telecom or UC provider that runs BroadWorks should ask that provider directly, this week, whether they have patched and rotated credentials. Waiting for a notification is too slow.

**What we're doing:** Flagging this for every vendor-risk questionnaire that touches telecom or UC providers, and tracking it as this week's highest-severity infrastructure finding.

**Recommended action:** Get written confirmation of patch and credential-rotation status from any telecom/UC vendor running BroadWorks within the next business cycle.
