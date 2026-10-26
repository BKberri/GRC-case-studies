# Control Mapping, eMudhra Intermediate CA Key Compromise

**Case ID:** 2026-10-Vendor-Advisory-eMudhra-CAKeyCompromise

## NIST CSF 2.0

| Function | Subcategory | Application |
|---|---|---|
| PROTECT | PR.DS-01, The confidentiality, integrity, and availability of data-at-rest are protected | Root cause, a key-generation ceremony flaw produced computable, weak private keys for trusted CA intermediates |
| GOVERN | GV.SC-07, The risks posed by suppliers and other third parties are identified and managed | eMudhra, as a third-party Certificate Authority, is a trust-critical supplier whose own ceremony failure propagated risk to every relying party |
| DETECT | DE.AE-02, Potentially adverse events are analyzed to better understand associated activities | Chrome's Certificate Transparency log review for rogue certificates issued from the compromised intermediates |
| RESPOND | RS.MI-02, Incidents are mitigated | Multi-vendor emergency blocking response across Chrome, Firefox, Android, Apple, Microsoft, Go, Node.js, and Linux distributions, 2026-10-17 through 2026-10-21 |

## NIST SP 800-53 Rev 5

| Control | Title | Application |
|---|---|---|
| SC-12 | Cryptographic Key Establishment and Management | Root cause, a flawed key-generation ceremony produced a weak, computable key set |
| SC-17 | Public Key Infrastructure Certificates | Directly implicated; the compromised material is intermediate CA certificate key pairs |
| SA-9 | External System Services | Reliance on a third-party Certificate Authority as an external trust service provider |
| IR-4 | Incident Handling | Emergency, multi-vendor coordinated response following the researcher's report |

## ISO/IEC 27001:2022 Annex A

| Control | Title | Application |
|---|---|---|
| A.8.24 | Use of Cryptography | Directly implicated; insufficient randomness in key generation is the technical root cause |
| A.5.19 | Information Security in Supplier Relationships | eMudhra's role as a trust-critical CA vendor and the dependency this creates for every relying organization |
| A.5.24 | Information Security Incident Management Planning | Applies to the coordinated emergency response across browser, OS, and software vendors |

## CIS Controls v8

| Control | Safeguard | Application |
|---|---|---|
| Control 3 | 3.11, Encrypt Sensitive Data at Rest | Applied by analogy to cryptographic key material; the underlying failure was in key generation rather than storage, but key protection practices are the relevant safeguard family |
| Control 15 | 15.1, Establish and Maintain an Inventory of Service Providers | Applies to tracking the Certificate Authority as a trust-critical third-party service provider |

## Compensating Control Note

Because the ceremony flaw occurred upstream of any individual relying organization's own environment, no organization-side control could have prevented the original key-generation failure. The effective compensating control that limited broad impact was the automated, rapid-revocation infrastructure already built into major browsers (CRLSet, OneCRL); this incident demonstrates the value of that infrastructure while also showing its limits, since software that validates certificates against a locally cached bundle rather than a live revocation feed did not receive the same automatic protection.
