# Risk Assessment
## 2026-12-CISA-KEV-NemesIIS-ASPNET-RCE

## Risk Scoring
| Factor | Rating | Justification |
|---|---|---|
| Likelihood | 5 — Actively exploited in wild | CISA KEV-listed 2026-12-10; mass internet-wide exploitation attempts confirmed by GreyNoise, Shadowserver, and VulnCheck within 24 hours of disclosure |
| Impact | 5 — Full system compromise/data breach | Unauthenticated remote code execution on the affected IIS server, with no privilege or user-interaction precondition |
| Risk Score | 25 | Likelihood (5) x Impact (5) |
| Risk Rating | **Critical** | 20-25 band |

## Control Gap Analysis
- **Patch currency on legacy IIS/.NET deployments:** Default IIS sites and applications that do not set a modern TargetFramework value (including WSUS by default) remain exploitable until patched; organizations with long-lived legacy .NET applications are disproportionately exposed.
- **Internet-facing attack surface visibility:** VulnCheck's identification of 2M+ internet-facing IIS hosts underscores that asset inventories for internet-exposed web infrastructure are frequently incomplete; organizations must confirm every internet-facing IIS instance, not just known production web servers, has been patched.
- **WSUS as an overlooked exposure:** Windows Server Update Services, which itself distributes patches, is explicitly named as unprotected by the TargetFramework workaround — a patch-management-infrastructure-as-target scenario requiring direct patching rather than workaround reliance.
- **Detection tuning for this exploitation pattern:** Given the single-request, millisecond-execution exploitation profile, standard web application firewalls and IDS/IPS signatures tuned after public disclosure are the primary detection control; pre-disclosure coverage was not possible for a zero-day of this type.

## Residual Risk
Residual risk reduces to **Low** once the December 2026 Patch Tuesday update is confirmed deployed on every internet-facing and internal IIS instance, including WSUS servers. Residual risk remains **Critical** for any unpatched instance given confirmed mass exploitation and the trivial, single-request exploitation path.
