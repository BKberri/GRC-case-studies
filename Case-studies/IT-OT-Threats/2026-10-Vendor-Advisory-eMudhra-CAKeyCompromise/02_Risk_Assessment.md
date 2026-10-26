# Risk Assessment, eMudhra Intermediate CA Key Compromise

**Case ID:** 2026-10-Vendor-Advisory-eMudhra-CAKeyCompromise | **Date:** 2026-10-23

## 1. Risk Statement

A flaw in an April 30, 2025 key-generation ceremony caused eMudhra to publish a weak, computable key set for eight intermediate CA certificates, six issuing TLS server certificates and two issuing code-signing certificates, into browser root store programs. Because a CA private key underpins the trust decisions of every relying party that chains to it, this compromise threatens the cryptographic trust foundation for TLS and code-signing across the internet, independent of whether the weak keys were ever actually exploited. eMudhra's own root-cause investigation into how the ceremony flaw occurred remains open.

## 2. Likelihood Assessment, Score: 3 (Possible, No Confirmed Exploitation Found)

No confirmed exploitation of the weak keys has been identified; Chrome's review of Certificate Transparency logs for rogue certificates issued from the compromised intermediates found none. However, the technical compromise itself is real and severe, the keys were genuinely computable, and residual-risk gaps are confirmed to exist in non-browser trust-checking software (notably macOS's curl reading a stale CA bundle, and Red Hat Enterprise Linux having no packaged fix at the time of the relevant bulletin). The combination of an unresolved root cause, a roughly 18-month window between key generation and discovery, and confirmed gaps in some relying software keeps likelihood above a purely theoretical level.

## 3. Impact Assessment, Score: 5 (Full Compromise of Cryptographic Trust Foundation)

A Certificate Authority private-key compromise undermines the cryptographic trust foundation for TLS and code-signing across every relying party, regardless of whether abuse has been detected. Any party that successfully computed one of the weak keys could, in principle, issue certificates trusted as if signed by eMudhra, enabling impersonation of TLS-protected services or the appearance of validly signed code. This is a foundational trust-infrastructure impact rather than a single-system impact, which is why it is scored at the maximum level even absent confirmed exploitation.

## 4. Risk Scoring

| Factor | Score | Basis |
|---|---|---|
| Likelihood | 3 | No confirmed exploitation found via CT log review, but the technical compromise is real and confirmed residual-risk gaps exist in non-browser trust-checking software |
| Impact | 5 | A CA private-key compromise undermines the cryptographic trust foundation for TLS and code-signing for every relying party, regardless of detected abuse |
| **Risk Score (L×I)** | **15** | |
| **Risk Rating** | **High** | 12-19 band |

## 5. Current Controls (Pre-Remediation)

Prior to the emergency response, the primary control in place was each browser's and operating system's standard, automated revocation infrastructure (Chrome's CRLSet, Firefox's OneCRL, and equivalent Apple/Microsoft/Android mechanisms), which exists precisely to allow rapid distrust of a compromised CA without a full software update cycle. These mechanisms performed as designed once the compromise was reported, but non-browser software that reads a locally cached CA bundle rather than querying a live revocation service was not covered by the same automated path.

## 6. Residual Risk (Post-Remediation)

**Medium.** The major browsers and operating systems blocked the affected intermediates within hours to a few days of the report, closing the highest-volume attack surface quickly. Residual risk remains elevated rather than fully resolved because: (1) eMudhra's root-cause investigation into the ceremony flaw is still open, leaving open whether the same flaw could recur or affect other key material; (2) non-browser trust-checking software, confirmed to include macOS's curl and Red Hat Enterprise Linux at the time of reporting, lagged the browser-side response; and (3) the CT log review that found no rogue certificates is not conclusive proof of non-exploitation given coverage and timing gaps.

## 7. Business Risk Translation (for Executive Audience)

A company that is supposed to issue the "locks" the entire internet trusts for secure connections and signed software accidentally handed out spare keys to some of those locks for roughly eighteen months before anyone caught it. The major browsers slammed the door shut within hours of being told, but some other software that relies on the same trust list, including tools built into some computers and servers, took longer to catch up, and the company that made the mistake still does not fully know how it happened.

---
*Sources: BleepingComputer, "Mozilla, Google, Apple block compromised eMudhra CA certificates"; The Hacker News, "Eight eMudhra CA Keys Compromised, Triggering Emergency Fixes Across Browsers and Software"; Help Net Security, "eMudhra security blunder left trusted CA signing keys exposed to anyone"; eMudhra, "Statement on Recent Certificate Security Incident"; Mozilla Bugzilla bug 2083449, "eMudhra: Private key compromise of Intermediate Certificates"; Qualys blog, "How to Identify Compromised eMudhra Certificates with Qualys."*
