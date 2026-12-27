# 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass
**Date:** 2026-11-02 | **Source:** AWS Security Bulletins | **Category:** AI-Governance (dual: Cloud-Security) | **Risk Rating:** High

## Summary
AWS published a security bulletin on 2026-10-28 for `strands-agents-tools`, an open-source Python library of pre-built tools for the Strands Agents SDK. The package's `environment` tool, which lets an AI agent inspect and manage environment variables on its own host, masks values that look like secrets by default, but before version 0.8.6 it accepted a masking override from the large language model itself, through the tool's own schema, rather than reserving that control for the human operator (CVE-2026-115415). Any content an affected agent processed could carry an instruction that disabled masking, after which the tool returned the host's environment variables in clear text, including cloud credentials and API keys, with no operator consent step. This is the third vendor-distinct instance this program has logged of the same architectural pattern: a security-relevant control implemented as a parameter the AI agent itself can set, rather than one enforced independently of the model (cf. CoreBreak, RR-049; the AWS Labs MCP-server batch, RR-051).

## Artifact Index
| File | Description |
|---|---|
| 01_Threat_Intelligence.md | Full technical threat intelligence report |
| 02_Risk_Assessment.md | Risk scoring and control gap analysis |
| 03_BIA.md | Business impact analysis |
| 04_Control_Mapping.md | Framework control mapping |
| 05_Executive_Summary.md | Board/CISO-level summary |
| 06_POAM_Remediation.md | Plan of Action & Milestones |

## Key Facts
- **CVE/Advisory ID:** CVE-2026-115415 (AWS Bulletin 2026-154-AWS; GitHub Security Advisory GHSA-qjx4-hg6g-2f34)
- **CVSS Score:** Not published by AWS in the bulletin reviewed
- **Affected Technology:** `strands-agents-tools` (PyPI) versions 0.1.0 through 0.8.5, specifically the `environment` tool
- **Frameworks Applied:** NIST AI RMF, ISO 42001, NIST CSF 2.0, NIST 800-53 Rev 5, MITRE ATLAS
- **Exploitation Status:** No confirmed in-the-wild exploitation reported by AWS; responsibly-disclosed design flaw, patched at disclosure
- **Vendor Due Date:** No CISA KEV listing (not federally mandated); AWS recommends immediate upgrade and credential rotation

## Related Cases
Third instance of this program's standing AI-agent-tool-trust-boundary finding category: see `AI-Governance/2026-08-AWS-Bulletin-CoreBreak-AgentToolInvocationBypass` (RR-049) for the tool-invocation-authorization precedent and `AI-Governance/2026-09-AWS-Bulletin-MCP-Server-InputValidation` (RR-051) for the database-write-boundary precedent. This case narrows the same pattern to credential secrecy, reinforcing this program's recommendation that any AI-agent tool's security-relevant parameters be reviewed for whether they are truly operator-only, independent of vendor.
