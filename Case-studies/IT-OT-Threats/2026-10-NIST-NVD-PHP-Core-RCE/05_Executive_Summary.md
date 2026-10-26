# Executive Summary, PHP Core Remote Code Execution Flaws ("PHP2Shell", CVE-2026-109618 & CVE-2026-109619)

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE | **Audience:** CISO / Board

## What Happened

Security researchers at Wiz discovered two critical flaws in the core PHP programming language, the technology that runs a very large share of the web, including many WordPress sites. Attackers were already attempting to exploit these flaws days before a fix existed, and details leaked publicly ahead of the researchers' planned coordinated disclosure, pushing PHP to ship an emergency fix a day earlier than originally planned.

## Why It Matters

Either flaw lets an attacker take over a web server with no login credentials at all, simply by sending it a request. Because PHP underlies roughly 70% of the internet by Wiz's estimate, the exposure is unusually broad, and the flaws had gone undetected in PHP for well over a decade. Notably, Wiz's researchers used frontier AI models to help find and chain these bugs into working attacks, one of the first widely reported cases of AI being used to discover a maximum-severity vulnerability at this scale, rather than simply helping defenders detect and triage already-known issues. That raises a governance question worth tracking independently of this specific patch: if AI can find bugs like this for researchers, it can do the same for attackers, and our AI governance program (consistent with NIST AI RMF's MAP and MANAGE functions, and ISO/IEC 42001) should treat this as a live example of dual-use AI capability.

## What We're Doing

1. Upgrading all PHP installations to the fixed versions (8.5.12, 8.4.27, 8.3.36, or 8.2.35) on an emergency basis.
2. Identifying and prioritizing migration off any end-of-life PHP branches (version 7.3 and earlier) that have no official fix available.
3. Reviewing logs for activity consistent with the exploitation-attempt patterns reported in industry telemetry, since attempts were observed before a patch existed.
4. Logging this case in our AI governance program as a reference point for dual-use offensive AI capability, independent of the patching workstream above.

## Business Risk in Plain Terms

This is not a theoretical bug report, it is a take-it-over-with-no-password flaw in software running a large portion of the internet, and attackers were already probing for it before anyone outside the research team knew it existed. The fact that it is not yet on the government's official "known exploited" list is a cataloging lag, not a signal that it is safe to wait.

## Recommended Executive Action

Approve emergency patch deployment outside the standard change window, request confirmation within 48 hours that all PHP-based systems, including any run by third parties or outside central IT's direct inventory, have been upgraded, and ask the AI governance program to formally log this case for the next review of our dual-use AI risk posture.
