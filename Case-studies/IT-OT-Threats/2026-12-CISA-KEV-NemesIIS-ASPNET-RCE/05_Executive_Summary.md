# Executive Summary
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE

**Bottom line:** A critical flaw in Microsoft's web server software (IIS running ASP.NET) lets an attacker take full control of a server with a single web request — no password needed. Attackers worldwide started exploiting it within a day of it becoming public, and researchers estimate over two million internet-connected servers run some version of the affected software. Microsoft has already released a fix.

**What happened:** A security researcher found the flaw (reportedly with AI-assistance) and it was fixed in this month's regular Microsoft update, but attackers began mass-scanning and exploiting unpatched servers almost immediately after the fix shipped and the details became public.

**Why it matters:** Any of our internet-facing web servers running this software — and notably, even our Windows patch-management server (WSUS) — could be fully compromised by one crafted request if unpatched. A compromised server can be used to steal data, deploy further malware, or serve as a launch point for additional attacks.

**What we're doing:** Treating this as an emergency patch-deployment priority this week, confirming every IIS server — including the patch server itself — is updated, and checking logs for signs of compromise on anything that wasn't already patched.

**Recommended action:** Confirm patch deployment on all IIS servers, internet-facing and internal, by end of week; review web server logs for any signs of compromise predating the patch.
