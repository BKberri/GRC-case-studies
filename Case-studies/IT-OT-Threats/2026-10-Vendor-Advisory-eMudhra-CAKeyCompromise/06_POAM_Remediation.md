# POA&M / Remediation Plan, eMudhra Intermediate CA Key Compromise

**Case ID:** 2026-10-Vendor-Advisory-eMudhra-CAKeyCompromise

| # | Weakness | Action | Resource | Milestone / Due Date | Status |
|---|---|---|---|---|---|
| 1 | Unknown exposure to the 8 affected eMudhra intermediates | Inventory all TLS and code-signing certificates in use to confirm whether any chain to the affected eMudhra intermediates | Security Architecture | Within 5 business days | Open |
| 2 | Non-browser software may lag browser-side blocking | Verify that all non-browser certificate-validating software (curl, system package managers, CI/CD code-signing pipelines, server TLS libraries) has received the applicable update rejecting the weak keys or distrusting the affected roots | IT Operations | Within 10 business days | Open |
| 3 | No confirmed exploitation, but CT log review is not conclusive | Review internal certificate inventories and, where feasible, Certificate Transparency logs for any unexpected certificates issued under the affected intermediates | SOC / IR Team | Within 10 business days | Open |
| 4 | eMudhra's root-cause investigation is still open | Track eMudhra's published root-cause findings and reassess this case's risk scoring once available | GRC Program | Ongoing | Planned |
| 5 | Root removal could break legitimate dependent services | Before considering full removal of the affected eMudhra roots from any internally managed trust store, confirm no production service depends on a certificate chaining to them | Infrastructure Team | Within 15 business days | Planned |

**Specific Patch / Configuration Reference:** Chrome CRLSet block on the 6 TLS intermediates (in place 2026-10-17, 19:45 UTC); Firefox OneCRL block (fully rolled out 2026-10-17, 22:59 UTC); Android block via Google Play Services (~2026-10-19, 22:00 UTC); Apple block (2026-10-19); Microsoft block (2026-10-20); Go runtime, Node.js, and several Linux distributions/packages shipped fixes rejecting the weak keys or removing the affected roots between 2026-10-20 and 2026-10-21. eMudhra has revoked all 8 certificates (exact revocation date not stated in sources reviewed). Confirm current patch/update levels against vendor advisories before closing items above, as some non-browser software, including Red Hat Enterprise Linux at the time of the relevant bulletin, had only a workaround rather than a packaged fix.

**Owner of Record:** Blaise Kingko (Program POA&M Owner) | **Last Updated:** 2026-10-23
