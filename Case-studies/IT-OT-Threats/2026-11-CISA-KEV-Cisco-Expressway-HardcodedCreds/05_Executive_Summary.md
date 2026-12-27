# Executive Summary
## 2026-11-CISA-KEV-Cisco-Expressway-HardcodedCreds

**Bottom line:** A critical flaw (CVSS 9.8) in Cisco's internet-facing video/collaboration gateway lets an outside attacker take full root control with no login required. Cisco disclosed it a month ago saying it saw no exploitation; the federal government now confirms it is being actively exploited, and there is still no workaround.

**What happened:** Clustered Cisco Expressway devices mishandle session cookies and certificate checks, letting an attacker who obtains a session cookie run any command as root on the device.

**Why it matters:** Expressway sits at the network edge by design, so this is reachable from outside the perimeter. A root compromise of the collaboration gateway is a foothold into the broader collaboration estate, and the one-month gap between "no known exploitation" and "actively exploited" shows how quickly an edge-device risk can escalate once attackers find it.

**What we're doing:** Flagging this as a priority patch item for any clustered Expressway deployment, and reviewing whether this is this organization's sixth Cisco-platform exposure of the year, reinforcing a standing elevated-risk category for this vendor's infrastructure products.

**Recommended action:** Confirm Expressway cluster configuration and patch status within 48 hours; there is no workaround, so unpatched clustered devices remain fully exposed until upgraded.
