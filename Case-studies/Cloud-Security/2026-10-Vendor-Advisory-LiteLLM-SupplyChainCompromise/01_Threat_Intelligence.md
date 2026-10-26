# Threat Intelligence: LiteLLM 1.107.0 Software Supply-Chain Compromise

## 1. Vulnerability Summary

| Field | Detail |
|---|---|
| Tracking ID | No CVE assigned |
| Affected Package/Images | LiteLLM 1.107.0 (PyPI, seven wheels covering macOS, Linux, Windows); container images tagged v1.107.0; floating tags `latest`, `main-latest`, `main-stable` resolved to the same compromised image at time of observation |
| Compromise Type | Software supply-chain compromise — malicious code injected into the official release/build pipeline and distributed through legitimate channels |
| CVSS | Not applicable — no CVE assigned |
| Disclosure Date | 2026-10-22 (public security-research reporting) |
| Exploitation Status | Confirmed executed in the wild during the exposure window; payload ran automatically at Python interpreter startup in any environment that installed the affected artifacts |
| Patch Availability | Remediation is removal/pinning away from the affected version and images, plus environment remediation — there is no "patch" in the traditional sense since the legitimate codebase itself was not altered |

## 2. Technical Description
The compromised build placed three files outside the normal `litellm/` package directory — `cook.pth`, `cook.py`, and `sitecustomize.py` — a combination that Python's interpreter loads and executes automatically on startup, independent of whether the `litellm` package is ever imported. This meant the payload ran in any environment that merely installed the compromised artifact, including environments that installed it as a transitive dependency and never used it.

The payload had two components: a credential stealer and a remote code loader. The stealer collected data across 16 credential categories — cloud and deployment access (AWS, Azure, Google Cloud, Kubernetes, Docker, Terraform, Vault, CI configuration), developer accounts and keys (Git, npm, PyPI, SSH, GPG, TLS private keys, `.env` files), AI tool credentials specifically (Codex, Claude, Gemini, Cursor, and others), browser login/cookie/history data, environment variables and cloud instance/service-account tokens, and LiteLLM's own proxy database credentials and model configuration when a `DATABASE_URL` was set. Collected data was encrypted before exfiltration to an external endpoint. The remote code loader fetched a pointer from a GitHub-hosted file and could download and execute additional Python code with no signature verification; at the time of examination the pointer returned an empty response, but the credential-collection component remained active regardless of the loader's payload status.

A build-provenance anomaly was identified in the compromised container build: its recorded source repository was "Berri-AI/litellm" — a one-character (hyphen) lookalike of the legitimate "BerriAI/litellm" repository. This indicates the attacker exploited a build/release-pipeline authorization gap rather than directly compromising the legitimate upstream source code. How the override was authorized, and whether the same workflow also produced the compromised PyPI wheels, is not established in the sources reviewed for this case.

As a secondary-source caveat: Upwind separately reported the `litellm-database` and `litellm-non_root` images on GHCR and `litellm/litellm` on Docker Hub as affected; this was not independently re-verified in the sources reviewed for this case and should be treated as unconfirmed pending direct verification.

## 3. Exploitation Timeline
- **2026-10-21, 10:51–11:06 UTC** — Malicious container build executes.
- **2026-10-21, 11:39:51 UTC** — Compromised PyPI wheels (LiteLLM 1.107.0) published.
- **2026-10-21, 11:46:30 UTC** — Socket's automated AI-assisted package scanner flags the wheels as malicious, approximately 7 minutes after publication — a notably fast detect-to-alert window.
- **2026-10-22** — Broad public security-research reporting and remediation guidance published (Socket, Phoenix Security, Help Net Security, SOCRadar, Kodem Security).

## 4. Framework Mapping
- **NIST CSF 2.0:** GV.SC (Cybersecurity Supply Chain Risk Management), ID.RA-1 (vulnerabilities identified and recorded), DE.CM-1 (networks and network services monitored), RS.MI-1 (incidents contained)
- **NIST SP 800-53 Rev 5:** SR-3 (Supply Chain Controls and Processes), SR-4 (Provenance), SA-12 (Supply Chain Protection), IR-4 (Incident Handling), AC-6 (Least Privilege)
- **ISO/IEC 27001:2022:** A.5.19 (Information security in supplier relationships), A.5.21 (Managing information security in the ICT supply chain), A.8.19 (Installation of software on operational systems)
- **CIS Controls v8:** 2.1 (Establish and Maintain a Software Inventory), 16.4 (Establish and Manage an Inventory of Third-Party Software Components), 16.11 (Leverage Vetted Modules or Services for Application Security Components)
- **NIST AI RMF:** GOVERN 1.5 (processes in place for assessing effectiveness of AI risk management, including third-party/supply-chain risk), MAP 3.5 (AI system components, including third-party software, mapped and documented)
- **ISO/IEC 42001:2023:** Clause 8.1 (Operational planning and control, including third-party component management for AI systems)

## 5. Recommended Immediate Action
Organizations running LiteLLM should immediately inventory every environment, lockfile, build cache, and container registry reference for version 1.107.0 and any image tag or digest matching the compromised build, with particular attention to floating tags (`latest`, `main-latest`, `main-stable`) that silently repoint to new digests without an explicit version bump. Any environment confirmed to have executed Python against an affected artifact should be treated as having had its process-readable secrets exposed, isolated from further use, and rebuilt from a reviewed, pinned artifact rather than upgraded in place — upgrading alone does not undo prior credential exposure or stop an already-running loader process.

**Risk Rating: Critical**

*Sources: Socket; Phoenix Security; Help Net Security; SOCRadar; Kodem Security.*
