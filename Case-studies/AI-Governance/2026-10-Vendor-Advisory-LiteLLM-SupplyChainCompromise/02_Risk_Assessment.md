# Risk Assessment: LiteLLM 1.107.0 Software Supply-Chain Compromise

## 1. Risk Statement
Organizations that installed LiteLLM 1.107.0 from PyPI, or pulled the matching v1.107.0 container images or the floating `latest`/`main-latest`/`main-stable` registry tags during the exposure window, risk having had cloud, developer, AI-tool, browser, and proxy-database credentials silently harvested and exfiltrated — with an additional, confirmed-dormant-at-time-of-review remote code-execution capability — through a payload that executed automatically at Python interpreter startup regardless of whether the package was ever imported or used.

## 2. Likelihood Assessment with Score
**Score: 4 (High)**

This was not a theoretical vulnerability but a real, executed malicious release that ran in production-adjacent environments for a measurable window before detection. The payload's startup-hook mechanism guaranteed execution on installation alone, maximizing the population of affected environments within the exposure window. The compromise was contained relatively quickly (approximately 7 minutes to automated detection), which tempers likelihood of prolonged exposure but does not reduce likelihood of at least some execution having occurred, given install automation (CI/CD, container builds, floating-tag pulls) that would have picked up the compromised artifact without human review.

## 3. Impact Assessment with Score
**Score: 5 (Severe)**

The credential stealer's scope — 16 categories spanning cloud/deployment access, developer and source-control credentials, AI-tool credentials, browser data, and LiteLLM's own proxy database credentials — combined with an active (if unused at time of examination) remote code-loading capability, constitutes a severe, wide-blast-radius compromise wherever the payload executed. Exposure of cloud and CI credentials alone could enable lateral movement into production infrastructure; exposure of AI-tool credentials (Codex, Claude, Gemini, Cursor) extends the blast radius into AI-development environments specifically.

## 4. Risk Scoring

| Factor | Score | Basis |
|---|---|---|
| Likelihood | 4 | Confirmed, executed, automatically-triggered compromise distributed through official channels; contained within roughly 7 minutes of publication but still a real-world execution event, not a theoretical flaw |
| Impact | 5 | 16-category credential stealer plus active remote-code-loading capability; blast radius spans cloud, developer, and AI-tool credential classes |

**Risk Score (L × I): 20**
**Risk Rating: Critical**

## 5. Current Controls (Pre-Remediation)
Prior to remediation, the primary control operating in most environments was automated package-registry scanning (as demonstrated by Socket's detection approximately 7 minutes post-publication) rather than any control internal to the affected organizations. Organizations relying on floating container tags had effectively no control against silent repointing to a compromised digest, since no version-number change would have triggered a review. Organizations with pinned, hash-verified dependency management and restricted outbound network egress from build/runtime environments had partial mitigating controls that would have limited, though not eliminated, exfiltration and loader risk.

## 6. Residual Risk (Post-Remediation)
Following removal of the affected version/images, credential rotation across all 16 targeted categories, and rebuild of any environment confirmed to have executed Python against the compromised artifact, residual risk reduces substantially but is not zero: rotation does not retroactively undo any use of harvested credentials that occurred before detection, and any environment not yet audited for the malicious file paths/hashes remains an unknown. Residual risk should be tracked as **Medium** until a full audit of lockfiles, build caches, build logs, and running containers is completed and documented, and all potentially-exposed credentials are confirmed rotated.

## 7. Business Risk Translation (for Executive Audience)
A trusted software update for a widely used AI infrastructure component silently stole passwords and access keys — including credentials for cloud accounts and AI coding tools — from any system that installed it, even if that system never actually used the software. The company that makes this component also had the same kind of incident earlier this year, which raises the question of whether it should keep being trusted with production access without additional safeguards.
