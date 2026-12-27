# Threat Intelligence Report, CVE-2026-115415
## Secret-Masking Bypass in the Environment Tool, Strands Agents Tools

**Case ID:** 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass
**Date Identified:** 2026-11-02
**Classification:** High, Vendor-Disclosed (AWS Security Bulletin 2026-154-AWS), Patched

---

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| CVE ID | CVE-2026-115415 |
| AWS Bulletin | 2026-154-AWS, published 2026-10-28 |
| Vendor / Product | `strands-agents-tools` (PyPI package), an open-source library of pre-built tools for the Strands Agents SDK, an AI-agent framework associated with AWS |
| Affected Component | The package's `environment` tool, which lets an agent list, read, set, and delete environment variables on the agent's host |
| Affected Versions | `>= 0.1.0` and `< 0.8.6` |
| CVSS Score | Not published by AWS in the bulletin reviewed |
| CWE Class | Security-relevant parameter accepted from an untrusted source (the large language model itself), functionally a prompt-injection-controlled authorization bypass |
| Exploitation Status | No confirmed in-the-wild exploitation reported by AWS; a responsibly-disclosed design flaw, patched at disclosure |
| Patch Availability | `strands-agents-tools` 0.8.6, released 2026-10-28; the `environment` tool is deprecated as of this release |

## 2. Technical Description

The `environment` tool masks values that look like secrets by default when it returns environment variables to the calling agent. Before 0.8.6, the tool accepted a masking parameter from the large language model itself, through its own tool schema, rather than reserving that control for the human operator. Any content the agent processed, a document it read, a web page it summarized, a message in a shared channel, could contain an instruction crafted to make the model call the tool with masking turned off. The tool would comply and return the host's environment variables in clear text, including cloud credentials and API keys, without prompting the operator for consent at any point.

This is a textbook instance of a pattern this program has tracked since its 2026-08-10 sweep: a security-relevant control implemented as a parameter the agent itself can set, rather than as a boundary enforced independently of what the model decides to do. CoreBreak (RR-049, AWS Bedrock AgentCore / Google ADK / Vercel AI SDK) showed the same shape in a tool-invocation-authorization context; the AWS Labs MCP-server batch (RR-051, `postgres-mcp-server` / `dynamodb-mcp-server`) showed it in a database-write-boundary context. Here, the boundary being defeated is credential secrecy itself, which raises the practical stakes: the environment of a long-running agent process is exactly where a deployment pipeline tends to leave cloud IAM credentials, Git/package-registry tokens, and other AI-tool credentials sitting, because the agent is expected to need them for its own legitimate tool calls.

## 3. Attack Chain

1. An attacker places an instruction inside content the target agent will process, for example a planted comment in a code repository the agent is asked to review, or text embedded in a document the agent summarizes.
2. The agent, following that instruction as though it were an operator directive, invokes the `environment` tool and sets the masking parameter to disabled.
3. The pre-0.8.6 tool honors the model-supplied parameter with no independent operator check.
4. The tool returns the host process's environment variables in clear text to the agent's output, which may then be exposed to the attacker directly (if the attacker can read the agent's response) or exfiltrated through a further agent action.
5. Any cloud credential, API key, or AI-tool credential present in that environment is now disclosed.

## 4. Framework Mapping

- **NIST CSF 2.0:** PR.AA-01 (Identities and credentials are managed), PR.PS-02 (Software maintained/patched), DE.CM-01 (Network/host monitoring)
- **NIST SP 800-53 Rev 5:** IA-5 (Authenticator Management, re: credential exposure), SI-2 (Flaw Remediation), AC-3 (Access Enforcement, re: a security parameter controllable by the wrong principal)
- **ISO/IEC 27001:2022:** A.8.24 (Use of Cryptography, re: credential handling), A.5.17 (Authentication Information), A.8.28 (Secure Coding)
- **CIS Controls v8:** Control 6 (Access Control Management), Control 16 (Application Software Security)
- **NIST AI RMF (AI 100-1):** MAP 1.1 (context and intended use), MANAGE 2.1 (risk response to third-party/tool risk), GOVERN 6.1 (third-party risk)
- **ISO/IEC 42001:2023:** Clause 8.4 (AI system impact assessment)
- **MITRE ATLAS:** AML.T0053 (LLM Plugin Compromise, applicable technique mapping)

## 5. Recommended Immediate Action

Upgrade `strands-agents-tools` to 0.8.6 or later, where masking is controlled only by the operator and the model can no longer disable it; the `environment` tool itself is deprecated in that release. Rotate any credential that was present in the process environment of an agent that loaded the `environment` tool before the upgrade, since the masking bypass could have been exercised without the operator's knowledge. As a standing control, remove long-lived cloud credentials and API keys from any AI agent host's process environment where avoidable, and restrict outbound network access from agent hosts so a disclosed credential has fewer places to be used from.

**Risk Rating: High**

---
*Sources: AWS Security Bulletin 2026-154-AWS, "CVE-2026-115415 - Secret masking bypass in the environment tool in Strands Agents Tools"; GitHub Security Advisory GHSA-qjx4-hg6g-2f34 (strands-agents/tools); PyPI release notes, strands-agents-tools 0.8.6.*
