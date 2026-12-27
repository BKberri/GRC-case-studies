# Threat Intelligence Report
## 2026-12-Vendor-Advisory-SAP-NetWeaver-SAMLAuthBypass
**Date:** 2026-12-16 | **Source:** Onapsis; SAP Security Patch Day; BleepingComputer; SecurityWeek | **Severity:** Critical | **Category:** Financial-Services

## Executive Overview
CVE-2026-120017 is a maximum-severity (CVSS 10.0) authentication-bypass vulnerability in SAP NetWeaver Application Server ABAP and the ABAP Platform, affecting any system with SAML 2.0 single sign-on enabled. The flaw stems from insufficient verification of incoming SAML assertions: NetWeaver's SAML Assertion Consumer Service (ACS) accepts a forged assertion without round-tripping it through the actual identity provider. An attacker who can reach the ACS endpoint (or any ICF service with SAML enabled) and who knows the name of an existing user — including SAP's own standard privileged accounts, SAP* and DDIC, which require no guessing — can authenticate as that user with no credentials and no identity-provider interaction. SAP shipped a fix on 2026-11-10 (SAP Security Note #3849308). Exploitation began roughly one month later, in the second week of December 2026, per Onapsis telemetry — a textbook "patch-gap" exploitation pattern in which attackers reverse-engineer the fix faster than the customer base applies it.

## Technical Details

### Primary Finding — CVE-2026-120017 (actively exploited, patched 2026-11-10)
- **CVSS Score:** 10.0 (Critical) — maximum possible score; multiple outlets independently confirm this rating
- **Vulnerability Type:** SAML 2.0 authentication bypass via insufficient assertion-signature/response verification
- **Affected Vendor/Product:** SAP NetWeaver Application Server ABAP and ABAP Platform, any deployment with SAML 2.0 SSO configured
- **Exploitation Method:** The attacker needs (a) network access to the SAML Assertion Consumer Service or any ICF service with SAML enabled, and (b) the username of an existing account. Because SAP* and DDIC are SAP's standard, universally-present privileged service accounts, no account enumeration is required for an attacker targeting the highest-privilege path. The system accepts a forged SAML response without verifying it against the identity provider, granting the attacker a fully authenticated session as the named user — effectively a superuser-equivalent logon with zero credentials.
- **Exploitation Status:** Onapsis confirms active exploitation beginning in the second week of December 2026, roughly one month after the patch shipped — consistent with attackers reverse-engineering the November 10 fix to construct a working exploit faster than affected organizations applied it.
- **Indicators of Compromise (per Onapsis):** A SAML metadata fetch immediately followed by a SAML POST with no corresponding identity-provider round trip; bursts of SAML POST requests in short succession; successful logons as SAP* or DDIC; and post-logon changes such as newly created users or elevated role assignments.

### Patch Status
Fixed. SAP Security Note #3849308, released 2026-11-10. Patching alone does not remove access an attacker may have already obtained during the pre-patch or patch-gap window — a full investigation for the IOCs above is required on any internet-reachable or otherwise exposed system.

### Why This Is a Financial-Services Finding
SAP NetWeaver AS ABAP is the technical foundation for SAP's ERP, finance, and HR product lines (ECC, S/4HANA, and numerous finance-specific SAP modules). A superuser-equivalent authentication bypass against this platform is, in practical terms, an authentication bypass against the general ledger, accounts payable/receivable, payroll, and financial-close processes of any organization running SAP for finance — placing this squarely in SOX Section 404 internal-controls-over-financial-reporting scope, in addition to standard IT security frameworks.

## Intelligence Source Links
- Help Net Security (Onapsis analysis): https://helpnetsecurity.com/2026/12/16/exploiting-cve-2026-120017-sap-netweaver-saml-vulnerability
- BleepingComputer: https://bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks
- SecurityWeek: https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/
- Action1 CVE Database: https://www.action1.com/vulnerabilities/cve-2026-120017/
