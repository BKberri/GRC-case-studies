# Threat Intelligence Report, eMudhra Intermediate CA Key Compromise
## Eight eMudhra Intermediate Certificates Compromised by a Weak Key-Generation Ceremony

**Case ID:** 2026-10-Vendor-Advisory-eMudhra-CAKeyCompromise
**Date Identified:** 2026-10-23
**Analyst:** Blaise Kingko
**Classification:** High, Vendor-Disclosed, Root-Cause Investigation Ongoing

---

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| Tracking ID | Mozilla Bugzilla Bug 2083449, "eMudhra: Private key compromise of Intermediate Certificates" |
| Issuing CA / Scope | eMudhra; 8 intermediate CA certificates affected, 6 issuing TLS server certificates and 2 issuing code-signing certificates |
| Root Cause | A flaw in an April 30, 2025 key-generation ceremony produced a second, weak key set alongside the properly generated set; the weak set is the one that was published into browser root store programs. eMudhra states its root-cause investigation into how the ceremony flaw occurred is still ongoing as of this report |
| CVSS | Not confirmed against a primary CVE database as of this report; no CVE identifier for this incident was confirmed in the sources reviewed, which is flagged here as a data-quality caveat consistent with prior cases in this register that noted inconsistent CVSS/KEV-status reporting across secondary sources |
| Discovery Date | A researcher reported the compromise to browser root programs on the evening of 2026-10-17 |
| Exploitation Status | No confirmed exploitation; Chrome searched Certificate Transparency logs for rogue certificates issued from the compromised intermediates and found none, which is reassuring but not conclusive, as CT log coverage and timing gaps mean a sufficiently careful attacker's misuse could be missed |
| Remediation Status | All 6 affected TLS intermediates and both code-signing intermediates were blocked across major browser/OS root store programs between 2026-10-17 and 2026-10-20; eMudhra has revoked all 8 certificates (exact revocation date not stated in sources reviewed); residual exposure remained in some non-browser trust-checking software after the browser-side response concluded (see Section 2) |

## 2. Technical Description

Eight eMudhra intermediate CA certificates, six used to issue TLS server certificates and two used to issue code-signing certificates, had private keys that were weak enough to be computed directly from their public certificates due to insufficient randomness introduced during generation. The root cause is a flaw in an April 30, 2025 key-generation ceremony that produced a second, weak key set alongside the intended, properly generated set; the weak set was the one that ultimately got published into browser root store programs rather than the correctly generated keys. eMudhra states that it is still investigating exactly how the ceremony flaw occurred, and that root cause should be treated as unresolved as of this report. A researcher reported the compromise to browser root programs on the evening of 2026-10-17, triggering an emergency, multi-vendor response.

Browsers receive revocation and distrust data automatically and were protected within hours, but many non-browser consumers of the same trust stores do not check revocation the same way. Notably, macOS's built-in curl was still reported as trusting the compromised chain because it reads a CA bundle file that Apple had not yet updated at the time of reporting, and Red Hat Enterprise Linux had no packaged fix at the time of the relevant bulletin, only a workaround. Root programs also had to balance revocation speed against availability, since removing the compromised roots outright would break legitimate sites that chain to them. Whether the weak keys were actually exploited by an attacker before discovery remains unknown; Chrome's search of Certificate Transparency logs for rogue certificates issued from the compromised intermediates found none, a reassuring but not conclusive result given CT log coverage and timing limitations.

## 3. Incident and Response Timeline

- **2025-04-30**, a flaw in a key-generation ceremony produces a second, weak key set alongside eMudhra's properly generated set; the weak set is later published into browser root store programs. (This date predates discovery by nearly 18 months; the ceremony flaw itself is the root cause, not a 2026 event.)
- **Evening of 2026-10-17**, a researcher reports the compromise to browser root programs, triggering the emergency response below.
- **2026-10-17, 19:45 UTC**, Chrome has a CRLSet block on the 6 TLS intermediates in place, the same day as the report.
- **2026-10-17, 22:59 UTC**, Firefox's OneCRL block is fully rolled out.
- **2026-10-19, ~22:00 UTC**, Android, via Google Play Services, blocks the affected certificates.
- **2026-10-19**, Apple blocks the affected certificates.
- **2026-10-20**, Microsoft blocks the affected certificates.
- **2026-10-20 to 2026-10-21**, the Go runtime, Node.js, and several Linux distributions/packages ship fixes that reject the weak keys or remove the affected roots.
- **Undated (after discovery)**, eMudhra revokes all 8 certificates; the exact revocation date is not stated in the sources reviewed.
- **2026-10-23 (Date Identified)**, this program's threat-intelligence sweep captures the incident. This date reflects when the sweep identified the case, approximately six days after the initial researcher report and two to six days after the primary browser/OS emergency responses were already in place; it is not the date the incident began, which traces back to the April 30, 2025 ceremony, nor the date of the emergency response, which ran 2026-10-17 through 2026-10-21.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.DS-01 (Protection of data-at-rest, applied to cryptographic key material), GV.SC-07 (Third-Party/Supply Chain Risk, applied to CA/root-of-trust vendor dependency), DE.AE-02 (Anomaly/Event Analysis, applied to CT log review for rogue certificates), RS.MI-02 (Incident Mitigation, applied to the multi-vendor emergency blocking response)
- **NIST SP 800-53 Rev 5:** SC-12 (Cryptographic Key Establishment and Management), SC-17 (Public Key Infrastructure Certificates), SA-9 (External System Services, applied to reliance on a third-party CA), IR-4 (Incident Handling)
- **ISO/IEC 27001:2022:** A.8.24 (Use of Cryptography), A.5.19 (Information Security in Supplier Relationships, applied to CA/vendor trust dependency), A.5.24 (Information Security Incident Management Planning)
- **CIS Controls v8:** Control 3 (Data Protection, applied to cryptographic key material), Control 15 (Service Provider Management, applied to the CA as a trust-critical third party)

## 5. Recommended Immediate Action

Confirm whether any organizationally managed TLS or code-signing certificates chain to the eight affected eMudhra intermediates, and verify that every relevant trust store, browser, operating system, language runtime, and any software that validates certificates independently of browser-managed revocation, such as curl or system package managers, has received the applicable block or update. Treat non-browser trust-checking paths as the primary residual-risk surface, since they do not automatically inherit browser-side CRLSet/OneCRL protections, and track eMudhra's root-cause findings for reassessment once published.

**Risk Rating: High**

---
*Sources: BleepingComputer, "Mozilla, Google, Apple block compromised eMudhra CA certificates"; The Hacker News, "Eight eMudhra CA Keys Compromised, Triggering Emergency Fixes Across Browsers and Software"; Help Net Security, "eMudhra security blunder left trusted CA signing keys exposed to anyone"; eMudhra, "Statement on Recent Certificate Security Incident"; Mozilla Bugzilla bug 2083449, "eMudhra: Private key compromise of Intermediate Certificates"; Qualys blog, "How to Identify Compromised eMudhra Certificates with Qualys."*
