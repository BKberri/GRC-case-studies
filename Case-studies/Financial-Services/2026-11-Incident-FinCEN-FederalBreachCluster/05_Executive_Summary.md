# Executive Summary
## Federal Agency Breach Cluster — FinCEN, CIA/ODNI, FBI NCIC
**Date:** 2026-11-30 | **Prepared by:** GRC Intelligence Program | **Classification:** Critical

## What Happened
Within one week, three separate U.S. federal entities disclosed cybersecurity incidents: the FBI's national criminal-records database, an intelligence-community open-source-intelligence network shared by the CIA and the Director of National Intelligence's office, and the Treasury Department's financial-crimes enforcement unit (FinCEN), which took part of its regulatory filing system offline and extended filing deadlines for financial institutions. Separately, independent researchers showed that Treasury itself had left five subdomains exposed to takeover for months through a basic cloud cleanup gap, discovered in August and still unresolved. Officials say the incidents are not confirmed to be connected to one another.

## Why It Matters
This is not primarily a story about any one vulnerability — it is a reminder that the federal systems our compliance programs depend on (regulatory filing portals, law-enforcement data, government web infrastructure) are not an infallible trust anchor. When the agency that receives our mandatory financial-crime filings is itself dealing with a security incident, that becomes our risk too, in ways most third-party risk programs do not formally track.

## What We Are Doing About It
- Documenting our organization's reliance on FinCEN's published filing-deadline extension in our own compliance file, in case an examiner asks later
- Adding "regulatory-filing-system unavailability" as a named scenario in our AML/BSA business continuity plan
- Reviewing our own cloud environment for the same class of gap found at Treasury: any Elastic IP address we have released must have its DNS record removed at the same time, not as a separate forgotten step
- Treating any unsolicited communication claiming to be from a federal .gov domain with extra scrutiny for the time being

## Bottom Line
The specific, actionable takeaway for us is the cloud cleanup gap, not the headlines: confirm this week that every AWS Elastic IP our organization has ever released also had its DNS record removed, because that is precisely the kind of simple, cheap fix that took a federal agency over 90 days to close once it was already told about it.
