# Plan of Action & Milestones (POA&M): LiteLLM 1.107.0 Software Supply-Chain Compromise

| # | Weakness | Action | Resource | Milestone/Due Date | Status |
|---|---|---|---|---|---|
| 1 | Unknown exposure footprint — affected version/image prevalence not yet inventoried | Audit all lockfiles, build caches, build logs, and running containers (including those using floating tags) for LiteLLM 1.107.0 or matching compromised digests | Platform/DevOps engineering | T+3 days | Open |
| 2 | Potentially exposed credentials across 16 categories not yet rotated | Rotate all potentially-exposed credentials (cloud, CI, developer/source-control, AI-tool, browser, proxy database) for any environment confirmed or suspected to have executed the compromised artifact | Security engineering / IAM team | T+5 days | Open |
| 3 | Affected environments not isolated or rebuilt | For any environment confirmed to have executed Python against the compromised artifact, isolate the host/container, halt further Python/pip execution there, and rebuild from a reviewed, pinned artifact rather than upgrading in place | Platform/DevOps engineering | T+5 days | Open |
| 4 | Floating container tags in use, allowing silent repointing to compromised digests without version changes | Transition build/deploy pipelines to pinned, hash-verified image digests instead of floating tags (`latest`, `main-latest`, `main-stable`) | Platform/DevOps engineering | T+14 days | Open |
| 5 | No systematic hunt for known indicators of compromise (IOCs) | Hunt for the named malicious file hashes/paths (`cook.pth`, `cook.py`, `sitecustomize.py`) and review cloud/registry audit logs for misuse of any exposed credentials | Security operations / threat hunting | T+7 days | Open |
| 6 | Vendor release-pipeline controls unassessed | Formally reassess reliance on LiteLLM in production AI architectures, given this is its second supply-chain compromise this year; request/obtain vendor assurance on release-workflow authorization controls, approved-repository restrictions, and artifact-vs-source comparison practices | AI governance / vendor risk management | T+21 days | Open |
| 7 | No standing control to detect future repository-override or build-provenance anomalies | Implement artifact provenance verification (comparing published artifacts against intended source/commit) for all critical open-source AI infrastructure dependencies | Security architecture | T+30 days | Open |

**Specific Patch/Configuration Reference:** No official patch applies (the legitimate LiteLLM codebase was not altered); remediation is removal of version 1.107.0 and matching image tags/digests, migration to a subsequent reviewed and verified release, and full credential rotation as scoped above.

**Owner of Record:** Blaise Kingko (Program POA&M Owner) | **Last Updated:** 2026-10-26
