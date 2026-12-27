# Executive Summary
## 2026-11-AWS-Bulletin-StrandsAgentsTools-SecretMaskingBypass
**Date:** 2026-11-02 | **Prepared by:** GRC Intelligence Program | **Classification:** High

## What Happened
AWS fixed a flaw in one of the tools it publishes for building AI agents. The tool lets an agent look at its own host's configuration settings, and it is supposed to hide anything that looks like a password or an access key before showing it to anyone. Before the fix, the AI model itself could turn that hiding feature off, simply by being told to in whatever text it was processing. A planted instruction in a document or a code comment was enough. Once off, the tool handed over cloud credentials and other access keys in plain text, with no warning to the person running the agent.

## Why It Matters
We give AI agents real access to real systems so they can do real work, and we trust settings like "mask the secrets" to keep that access from leaking. This flaw shows that trust can be misplaced when the AI model itself is allowed to control the safety setting. The same shape of problem has now shown up in three different vendors' AI-agent tooling that this program has reviewed since August: a tool invocation that can do more than the operator intended, because the control meant to stop it was never truly independent of the model.

## What We Are Doing About It
- Confirm whether any AI agent we run uses the Strands Agents SDK's environment tool, and upgrade strands-agents-tools to version 0.8.6 or later (AI/Platform Engineering, target: within 5 business days)
- Rotate any cloud credential or API key that was present in the environment of an agent running the older version, since the bypass leaves no visible trace an operator would notice on its own (Security/Cloud Engineering, target: within 5 business days)
- Add a standard question to every future AI-agent tool review: can the model itself change a security setting, or is that setting locked to the human operator (AI Governance, target: next architecture review cycle)

## Bottom Line
Nobody has reported this flaw being used against a real system. AWS caught it and fixed it first. The lesson to carry forward is simple: before we trust an AI agent's safety setting, we need to know whether the AI itself can turn that setting off. If it can, that setting was never a real control.
