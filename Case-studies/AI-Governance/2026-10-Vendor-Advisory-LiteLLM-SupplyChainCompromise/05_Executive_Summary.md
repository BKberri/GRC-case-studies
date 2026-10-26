# Executive Summary: LiteLLM 1.107.0 Software Supply-Chain Compromise

## What Happened
A widely used open-source tool called LiteLLM — software that many companies use to connect their products to AI systems like ChatGPT, Claude, and Gemini — was tampered with at the source. Attackers gained the ability to publish an official-looking update (version 1.107.0) that secretly stole passwords and access keys from any computer that installed it, even if nobody actually used the tool. The stolen update was live for a short window before an automated security scanner caught it, roughly seven minutes after it was published.

## Why It Matters
This was not a minor bug — it was a real, functioning attack distributed through a channel that developers trust by default. The stolen credentials covered cloud accounts, developer tools, AI coding assistants, and browser-saved logins, meaning a single installed update could expose a wide range of a company's most sensitive access. No official vulnerability tracking number (CVE) was issued for this incident, which is itself notable: it shows that serious security failures can happen through trusted software distribution without ever being formally catalogued.

## What We're Doing
1. Documenting this incident in full so it is tracked as a known supply-chain event, even without a formal CVE.
2. Mapping it against recognized security and AI-governance frameworks (NIST, ISO, CIS) to show how established controls would detect or prevent this type of compromise.
3. Producing a remediation plan with specific, assignable actions and target dates.
4. Flagging the vendor's second supply-chain incident this year as a reason to reassess continued reliance on this component in production AI systems.

## Business Risk in Plain Terms
If any system in the company installed the affected update, there is a real chance that passwords and access keys were quietly copied out. Simply updating to a newer, clean version does not undo that — if the theft already happened, those credentials need to be changed regardless of what version is installed now.

## Recommended Executive Action
Direct IT and engineering leadership to confirm whether this software was installed anywhere in the company's systems during the affected window, and if so, treat it as a confirmed credential-exposure event requiring password and access-key resets — not merely a software update. Separately, ask the team responsible for AI tooling decisions to formally reassess whether continuing to rely on this vendor, given its second such incident in one year, requires additional safeguards or contractual assurances before further use in production.
