# Risk Assessment
## 2026-11-CISA-KEV-SonicWall-SAML-MFABypass

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | Confirmed by SonicWall and CISA KEV |
| Impact | 5 — Full system compromise / data breach | MFA bypass on a remote-access gateway grants effectively unrestricted network-level access, equivalent in practice to full perimeter compromise |
| Risk Score | 25 | Likelihood (5) × Impact (5) |
| Risk Rating | **Critical** | 20–25 band |

## Control Gap Analysis
- **MFA enforcement reliability:** Failed — the specific SAML-MFA enforcement implementation on this platform could be bypassed by vendor-side logic flaw, not by any customer misconfiguration.
- **Defense in depth beyond MFA:** Partial — organizations that layered network-level access restrictions (IP allowlisting, geofencing) on top of MFA retain some residual protection even with MFA bypassed; those relying on MFA as the sole remote-access control have none.
- **Patch cadence for perimeter/remote-access devices:** Unknown per-organization; this device class has a documented 2026 pattern of rapid, repeated KEV listings (Ivanti, Check Point, Citrix, now SonicWall), arguing for expedited patch SLAs specifically for VPN/remote-access appliances.
- **Detection:** Unknown; MFA-bypass logins are difficult to distinguish from legitimate logins without specific behavioral/anomaly detection tuned to this bypass pattern.

## Residual Risk
Residual risk remains **High** for any organization that cannot retroactively distinguish MFA-bypassed sessions from legitimate ones in historical VPN logs between the vulnerability's introduction and patch application — a full session/credential audit for the exposure window is warranted.
