# Control Mapping
## 2026-11-CISA-KEV-VMware-vCenter-AuthBypass

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-05 | Authentication can be bypassed via an alternate path/channel; identity verification is not reliably enforced |
| PROTECT | PR.PS-04 | Virtualization control-plane software patch management did not account for a zero-workaround critical flaw |
| DETECT | DE.CM-01 | Network/host monitoring for the management plane must specifically cover ARMORY CASTLE/UNC5221-associated post-compromise TTPs |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| IA-2 | Identification and Authentication | Alternate-path authentication bypass defeats identity verification for the virtualization control plane |
| SC-7 | Boundary Protection | Management-plane network exposure is a contributing risk factor; segmentation of vCenter from general network access should be verified |
| SI-2 | Flaw Remediation | No workaround exists; patch deployment timeline is the only mitigating control |

### ISO/IEC 27001:2022
| Annex A Control | Finding |
|---|---|
| A.8.5 | Secure authentication controls for the virtualization management plane were bypassable via an alternate channel |
| A.8.9 | Configuration management should include verification that vCenter management interfaces are not exposed beyond a dedicated management network |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 4 | Secure Configuration of Enterprise Assets and Software | Management-plane network exposure and configuration should be hardened against alternate-path authentication bypass patterns |
| Control 7 | Continuous Vulnerability Management | Zero-workaround critical CVE requires emergency, out-of-cycle patch deployment |
