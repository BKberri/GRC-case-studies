# Control Mapping
## 2026-11-CISA-KEV-SonicWall-SAML-MFABypass

### NIST CSF 2.0
| Function | Subcategory | Finding |
|---|---|---|
| PROTECT | PR.AA-03 | Multi-factor authentication enforcement on remote access failed at the vendor-implementation level |
| PROTECT | PR.AA-05 | No compensating network-level control (e.g., IP allowlisting) confirmed as defense-in-depth beyond MFA |
| DETECT | DE.CM-03 | No confirmed detection capability for MFA-bypass login patterns specific to this vulnerability class |
| RESPOND | RS.AN-03 | Forensic review requires distinguishing MFA-bypassed sessions from legitimate sessions in VPN logs |

### NIST SP 800-53 Rev 5
| Control | Name | Finding |
|---|---|---|
| IA-2(1) | Multi-factor Authentication | MFA enforcement bypassable via vendor logic flaw |
| AC-17 | Remote Access | Remote-access gateway's core authentication control failed |
| AU-6 | Audit Record Review | VPN logs require retroactive review to distinguish bypass sessions |

### ISO/IEC 27001:2022 Annex A
| Clause | Control | Finding |
|---|---|---|
| A.8.5 | Secure authentication | MFA enforcement implementation defect |
| A.8.20 | Networks security | Remote-access gateway lacked additional network-layer compensating controls |

### CIS Controls v8
| Control | Safeguard | Finding |
|---|---|---|
| Control 6 | Access Control Management | MFA, the primary access control for this remote-access path, was bypassable |
| Control 12 | Network Infrastructure Management | Perimeter remote-access device required emergency out-of-band patching |
