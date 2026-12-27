# Control Mapping
## 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass

## Applicable Frameworks
NIST AI RMF for the AI-agent third-party-tooling risk-management gap; ISO 42001 for AI management-system impact-assessment alignment; NIST CSF 2.0 and NIST 800-53 Rev 5 for the underlying access-enforcement and credential-management control failures; MITRE ATLAS for the AI-specific technique mapping.

## Control Mapping Table
| Framework | Control ID | Control Name | Applicability | Gap / Status |
|---|---|---|---|---|
| NIST AI RMF | MANAGE 2.1 | AI risks are prioritized and treated based on assessed impact | A security-relevant parameter was reachable from model-controlled input with no independent operator check | Gap (vendor, now fixed) |
| NIST AI RMF | GOVERN 6.1 | Policies and procedures address AI risks from third-party resources | Reinforces need for an org-level review of which AI-agent tool parameters are operator-only versus model-settable, across every agent vendor in use | Gap |
| NIST AI RMF | MAP 1.1 | Context and intended use of the AI system are established | Pre-release design did not treat "who can set the masking parameter" as a context-relevant trust-boundary question | Gap (vendor) |
| ISO 42001 | 8.4 | AI system impact assessment | An impact assessment for an agent tool that reads host environment variables should explicitly test whether a model-controlled parameter can defeat the tool's own stated safety default | Gap |
| NIST 800-53 | AC-3 | Access Enforcement | Direct root cause - the tool enforced a security decision based on a parameter from the LLM rather than the operator | Gap (vendor, now fixed) |
| NIST 800-53 | IA-5 | Authenticator Management | Reinforces the standing control gap of long-lived credentials sitting in an agent host's process environment, reachable by any sufficiently-privileged tool | Recommended standing control |
| MITRE ATLAS | AML.T0053 | LLM Plugin Compromise | The finding fits the pattern of a tool the agent invokes performing an action (disclosing secrets) broader than the agent's configured intent authorized | Applicable technique mapping |

## Control Narrative
At root, this is an access-enforcement defect (AC-3) that happens to surface through an AI-agent tool rather than a conventional API, which is why NIST AI RMF's MANAGE and GOVERN functions are the more precise lens than a conventional vulnerability-management framing alone. The fix (operator-only masking control) is necessary but not sufficient on its own: the governance-relevant finding is that AWS's own reference tooling for its AI-agent SDK shipped a security parameter reachable from the model, the same architectural mistake this program has now logged across three different vendors in three different contexts (CoreBreak's tool-invocation authorization, the AWS Labs MCP servers' database-write boundary, and here, credential-masking). This program recommends treating "which parameters of an agent tool are operator-only versus model-settable" as a standing question in every AI-agent integration review, independent of vendor, consistent with the standing MCP/agent-tool-trust-boundary category this program has tracked since 2026-08-10.
