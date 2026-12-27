# Executive Summary
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE

**Bottom line:** A newly-discovered Windows flaw, nicknamed "IIS2Bleed," lets an attacker steal security keys from our web servers and, per researcher-published proof-of-concept code, use those keys to take full control of the server. Microsoft initially rated this a lower-severity information leak; researchers proved within days that it chains into complete takeover, and the federal government has now confirmed active exploitation.

**What happened:** Microsoft patched this flaw on December 8. Within two days, researchers published code showing how to steal server secrets using it; a day after that, a second group published a claimed full takeover using those stolen secrets. CISA added it to its confirmed-exploited list on December 16.

**Why it matters:** This affects any of our web servers running IIS with newer web protocols (HTTP/2 or HTTP/3) enabled. Critically, simply installing the patch does not undo the damage if an attacker already stole our server's security keys before we patched — those stolen keys remain usable. We need to both patch and rotate keys.

**What we're doing:** Patching every affected server with the correct update for its version, and — in parallel, not afterward — rotating the cryptographic keys on any server that was internet-facing or otherwise exposed since the patch's December 8 release date, since those keys may already be in an attacker's hands.

**What we need from leadership:** Approval to treat key rotation as mandatory, not optional, even on servers we patch quickly — this is the step most organizations will skip, and it's the step that actually closes the door an attacker may have already opened.
