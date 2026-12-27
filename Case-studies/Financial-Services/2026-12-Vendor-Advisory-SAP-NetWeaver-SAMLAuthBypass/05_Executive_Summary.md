# Executive Summary
## 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass

**Bottom line:** A maximum-severity flaw in our SAP finance/ERP platform lets an attacker log in as our system's own highest-privilege account — with zero credentials — if single sign-on is enabled. SAP fixed it a month before attackers started exploiting it, which means any system we haven't yet patched has been a live target since early December.

**What happened:** SAP shipped a fix on November 10. Security researchers (Onapsis) confirmed in mid-December that attackers are actively exploiting the flaw against systems that haven't applied it, using SAP's own standard "superuser" account name — information that requires no guessing, since every SAP system has it.

**Why it matters:** SAP NetWeaver is the technical foundation under our financial reporting, payroll, and vendor/customer master data. An attacker with superuser access here can alter financial records, redirect vendor payments, or export sensitive data — the kind of event that triggers internal-controls and potentially public-disclosure obligations, not just a technical incident.

**What we're doing:** Fast-tracking the SAP patch outside our normal ERP change-management cycle given confirmed active exploitation, restricting network access to the affected login component in the meantime, and reviewing system logs back to November 10 for any sign this was already used against us.

**What we need from leadership:** Approval for an emergency SAP patch window outside the standard testing cycle, and advance notice that if our log review finds evidence of prior unauthorized access, this becomes a SOX internal-controls and potential audit-committee matter, not only a security fix.
