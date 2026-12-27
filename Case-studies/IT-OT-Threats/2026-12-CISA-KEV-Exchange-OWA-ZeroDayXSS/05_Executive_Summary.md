# Executive Summary
## 2026-12-CISA-KEV-Exchange-OWA-ZeroDayXSS

**Bottom line:** A flaw in our webmail platform (Outlook Web Access, used with on-premises Exchange Server) is being actively exploited, and there is no fix available yet. An attacker only needs to send a crafted email — if someone opens it in a browser, the attacker can read or send mail as that person. The federal government's fix-it deadline already passed without Microsoft shipping a patch.

**What happened:** A security researcher found and reported the flaw on December 7; attackers are already exploiting it. Microsoft has a temporary fix available but not a permanent one, and has given no date for when the real fix will ship.

**Why it matters:** If exploited against one of our mailboxes — especially an executive or finance mailbox — an attacker could read sensitive correspondence or send fraudulent instructions that appear to come from a trusted colleague. This is the same playbook behind costly business-email-compromise fraud.

**What we're doing:** Applying Microsoft's temporary mitigation across all on-premises Exchange servers this week, and watching mailbox activity for anything unusual, since the temporary fix doesn't close the hole completely in every browser configuration.

**Recommended action:** Confirm the temporary mitigation is deployed on every on-premises Exchange server by end of week; brief staff, especially executives and finance, to be cautious with unexpected emails until a real patch ships.
