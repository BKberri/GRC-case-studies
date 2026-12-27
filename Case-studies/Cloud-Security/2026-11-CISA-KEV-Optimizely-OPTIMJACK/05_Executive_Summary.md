# Executive Summary
## Optimizely "OPTIMJACK" Script Compromise
**Date:** 2026-11-30 | **Prepared by:** GRC Intelligence Program | **Classification:** High

## What Happened
A third-party website tool we and roughly 178 other organizations (including BBC, CNN, Zoom, and HSBC) use for running website experiments was compromised at the vendor level. Attackers used it to serve malicious code — including a payment-card skimmer — directly to visitors of affected websites, without the affected organizations' own systems ever being touched. The U.S. government's cybersecurity agency has now officially confirmed the underlying flaw (CVE-2026-132224) as actively exploited.

## Why It Matters
We had no way to detect or stop this ourselves, because the compromised code was served from the vendor's own infrastructure, not ours. This is the risk of embedding any third-party script on our website: we inherit the vendor's security posture on pages our customers trust us to protect, especially payment pages.

## What We Are Doing About It
- Confirming whether we use Optimizely, and on which pages, including any payment-adjacent pages
- Reviewing for any signs our own site served the malicious payload during the exposure window
- Building a complete inventory of every third-party script running on our website, starting with payment and login pages
- Implementing ongoing monitoring that would flag if any payment-page script changes unexpectedly, rather than relying on the vendor to tell us

## Bottom Line
Leadership should expect this question at our next PCI-DSS assessment regardless of whether we use Optimizely specifically: can we prove, today, exactly which third-party scripts run on our payment pages and that none of them have changed without our authorization?
