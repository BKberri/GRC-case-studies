# Risk Assessment
## 2026-12-CISA-KEV-IIS2Bleed-HTTPSys-MachineKeyRCE

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-12-16 confirms active exploitation; public PoCs for both the disclosure stage and a claimed full RCE chain appeared within days of patch release |
| Impact | 5 — Full system compromise | Chain terminates in remote code execution via ViewState deserialization using stolen machine keys; even absent the RCE stage, machine-key and web.config disclosure alone enables credential theft and session forgery across every application on the server |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Vendor severity rating understated real-world risk:** Microsoft's own CVSS (7.5) and "Exploitation Less Likely" assessment significantly understated the exploitability of the full attack chain (independently scored 9.8); organizations relying solely on vendor CVSS for patch prioritization would have deprioritized this finding relative to its actual risk. This is a documented rating-methodology lesson: chain impact, not component-level CVSS, should drive prioritization for information-disclosure flaws adjacent to credential material.
- **Patching does not remediate prior key exposure:** Because ASP.NET machine keys remain cryptographically valid after patching, any server exposed to the internet or an untrusted network segment between disclosure (publicly known by 2026-12-10) and patch deployment requires mandatory key rotation — a step frequently omitted from standard patch-and-verify workflows.
- **HTTP/2 and HTTP/3 adoption as a new, less-mature attack surface:** HTTP/1.1 is explicitly unaffected; organizations that enabled HTTP/2 or HTTP/3 for performance reasons without corresponding security review of the newer protocol handling inherited this exposure.
- **IT/OT convergence via Siemens-branded Windows IIS deployments:** Siemens advisory SSA-774070 confirms affected Siemens products share the underlying Windows/IIS stack, meaning this is not purely an enterprise-IT finding — any Siemens industrial software hosted on an affected Windows build carries the same exposure, requiring OT asset owners to be included in the patch-and-key-rotation scope.

## Residual Risk
Residual risk remains **High** until (1) every affected server is confirmed patched to the correct KB for its edition, and (2) ASP.NET machine keys are rotated on every server that was internet-exposed or reachable from an untrusted segment between public disclosure and patch deployment. Patch compliance alone, without key rotation, leaves a documented and publicly-demonstrated path to full compromise using already-stolen key material.
