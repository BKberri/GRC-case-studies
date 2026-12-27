# Control Mapping
## Optimizely "OPTIMJACK" Script Compromise (CVE-2026-132224)

## Applicable Frameworks
Cloud/SaaS third-party script supply-chain track: NIST CSF 2.0, NIST 800-53 Rev 5, CIS Controls v8, PCI DSS v4.0 (payment-page-specific requirements directly applicable given the skimmer payload).

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST CSF 2.0 | PR.PS-04 | Log records generated/available | Script-content-change logging for third-party embeds | Gap |
| NIST 800-53 Rev 5 | SA-9 | External System Services | Vendor content-integrity assurance requirement | Gap |
| NIST 800-53 Rev 5 | SC-18 | Mobile Code | Governs execution of dynamically-served script content; directly applicable | Gap |
| CIS Controls v8 | Control 16.4 | Inventory of Third-Party Software Components | No current third-party script inventory in most organizations | Gap |
| PCI DSS v4.0 | Req. 6.4.3 | Payment-page script inventory and authorization | Directly triggered by skimmer payload on payment-adjacent pages | Gap (where unaddressed) |
| PCI DSS v4.0 | Req. 11.6.1 | Change/tamper-detection mechanism for payment pages | Would have detected the OPTIMJACK payload substitution | Gap (where unaddressed) |

## Control Narrative
This finding maps almost entirely to third-party script governance rather than conventional infrastructure security controls. The preventive control gap is CIS Control 16.4 and PCI DSS 6.4.3: without a maintained inventory of every third-party script running on every page, an organization cannot even scope its exposure when an incident like this is disclosed, let alone prevent it. The detective control gap is PCI DSS 11.6.1: a payment-page change/tamper-detection mechanism, checking script content and HTTP headers against a known-good baseline on a defined cadence, is purpose-built to catch exactly this failure mode and should be treated as a standing operational control, not an annual assessment checkbox. NIST 800-53 SC-18 (Mobile Code) is the underlying control family governing dynamically-served script execution in general, and organizations should apply it to any vendor relationship where the vendor, not the organization, controls the content served to end-user browsers.
