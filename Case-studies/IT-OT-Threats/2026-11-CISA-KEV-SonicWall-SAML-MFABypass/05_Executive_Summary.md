# Executive Summary
## 2026-11-CISA-KEV-SonicWall-SAML-MFABypass

**Bottom line:** A confirmed, actively exploited flaw in SonicWall's SSL-VPN let attackers bypass multi-factor authentication outright. MFA is the control most organizations count on to stop a stolen password from becoming a full network breach, and here it failed by design, not by user error.

**What happened:** SonicWall confirmed attackers were exploiting a flaw in how its SSL-VPN enforces SAML-based MFA, and shipped a patch. CISA added it to its list of actively exploited vulnerabilities on November 6. That date fell inside last week's report window and should have been caught then. We are logging it this week, dated to when it actually happened, per our standing practice of never burying a miss.

**Why it matters:** "MFA is on, so we're covered" was not true on this platform until patched. Every organization running SonicWall SSL-VPN needs to revisit that assumption now, not after the next audit cycle.

**What we're doing:** Treating this as an emergency-patch-tier finding and pushing for a retroactive log review, not just a forward patch.

**Recommended action:** Confirm SonicWall SSL-VPN patch status today. Separately, have IT operations pull VPN authentication logs for the exposure window and flag any session that lacks a verifiable MFA challenge.
