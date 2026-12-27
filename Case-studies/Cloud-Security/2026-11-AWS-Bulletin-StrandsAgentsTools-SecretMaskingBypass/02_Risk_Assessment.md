# Risk Assessment
## 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass

## Risk Scoring
| Method | Score | Rating |
|---|---|---|
| Likelihood x Impact Matrix | 3 x 5 = 15 | High |
| CVSS Base Score | Not published by AWS in the bulletin reviewed | Not available |
| FAIR Qualitative | High loss exposure - no confirmed exploitation, but the defect defeats a credential-secrecy control through a single crafted instruction, and the asset at risk (cloud IAM credentials, API keys) directly enables further compromise | High |

## Risk Narrative
Likelihood is scored at 3 (technically feasible) rather than higher because this is a responsibly-disclosed, already-patched design flaw with no confirmed in-the-wild exploitation, and triggering it requires an attacker to get crafted content in front of the specific agent deployment, not a direct network path. It is not scored lower than 3 because prompt injection via content an agent is asked to process (a document, a repository, a web page) is a well-established, low-skill attack vector, and this flaw required no novel technique beyond that. Impact is scored at 5 (full system compromise potential) rather than 4 because the specific data class at risk is cloud credentials and API keys, the kind of secret whose disclosure routinely converts a single tool-level bug into account-level or infrastructure-level compromise, consistent with this program's treatment of other credential-exposure findings (cf. RR-120, AWS SSM Agent SSRF exposing temporary IAM role credentials, impact 4; this finding is scored one point higher because the masking bypass directly returns the secret value itself rather than providing a path to reach a credential endpoint).

## Framework Control Gaps
- **NIST AI RMF MANAGE 2.1 (risk response for third-party AI tooling):** The masking control was implemented as a parameter the LLM could set, which is a MANAGE-function gap: the organization's actual exposure depended on a vendor design choice it had no visibility into until this disclosure.
- **NIST AI RMF GOVERN 6.1 (third-party risk):** Reinforces the recurring finding that AI-agent tool libraries from any vendor, including AWS's own open-source Strands Agents Tools, can ship a security-relevant parameter that is reachable from model-controlled input rather than reserved for the operator.
- **NIST 800-53 AC-3 (Access Enforcement):** Direct root cause - the tool enforced an access-relevant decision (whether to mask secrets) based on a parameter from the wrong principal (the model) rather than the operator.
- **NIST 800-53 IA-5 (Authenticator Management):** The pattern of leaving long-lived cloud credentials in an agent host's process environment, where any tool with sufficient access can read them, is itself a standing control gap independent of this specific CVE.

## Residual Risk Statement
After upgrading to `strands-agents-tools` 0.8.6 and rotating any credential that may have been exposed in an affected agent's environment, residual risk drops to Low-Medium. The remaining exposure is architectural: any future tool, from this vendor or another, that reads the host process environment inherits whatever credentials are stored there. Organizations should treat removing long-lived credentials from agent-host environments as the durable fix, not solely the version upgrade.
