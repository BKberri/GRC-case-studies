# Risk Assessment, CVE-2026-109618 & CVE-2026-109619 (PHP Core RCE, "PHP2Shell")

**Case ID:** 2026-10-NIST-NVD-PHP-Core-RCE | **Date:** 2026-10-21

## 1. Risk Statement

An unauthenticated remote attacker can achieve remote code execution against any PHP-based web application running an affected version, via either a memory-corruption defect triggered by an out-of-memory condition mid-request (CVE-2026-109618) or reuse of stale internal worker-process state across requests (CVE-2026-109619). Amazon telemetry recorded exploitation attempts beginning 2026-10-17, four days before PHP's emergency patch shipped, and Wiz Research estimates the exposed population at roughly 70% of the internet given PHP's overall footprint across the web, including WordPress and other PHP-based platforms.

## 2. Likelihood Assessment, Score: 5 (Actively Exploited in the Wild)

Amazon's broader telemetry reports exploitation attempts beginning four days before a patch existed, against unauthenticated, no-user-interaction-required flaws reachable by any attacker able to send requests to a PHP application. CISA stated on 2026-10-21 that it had not independently observed exploitation at that point, and PHP found no functional proof-of-concept among the public code it reviewed; neither point reduces the score, since the confirmed-attempt telemetry combined with the enormous unauthenticated attack surface and the scale of exposure (roughly 70% of the internet, per Wiz) supports the maximum likelihood rating.

## 3. Impact Assessment, Score: 5 (Full System Compromise)

Both CVEs achieve unauthenticated remote code execution, the maximum-severity outcome for a web-facing application, with no prerequisite conditions beyond reaching a vulnerable PHP installation. Given PHP's role as the runtime for a large share of the web, including CMS platforms such as WordPress, successful exploitation of either flaw can result in full compromise of the hosting server and any data it holds or can reach.

## 4. Risk Scoring

| Factor | Score | Basis |
|---|---|---|
| Likelihood | 5 | Confirmed active-exploitation-attempt telemetry (Amazon) beginning four days before patch availability; unauthenticated, no user interaction required; enormous attack surface (~70% of the internet, per Wiz) |
| Impact | 5 | Unauthenticated remote code execution |
| **Risk Score (L×I)** | **25** | |
| **Risk Rating** | **Critical** | 20–25 band |

## 5. Current Controls (Pre-Remediation)

Neither CVE has an available network-layer compensating control that reliably blocks exploitation, since both are defects in PHP core's own memory-handling logic; an unpatched, internet-facing PHP application is exposed regardless of surrounding perimeter controls. The absence of a confirmed-functional public PoC as of PHP's review may be slowing mass opportunistic exploitation somewhat, but this should not be relied upon given the exploitation-attempt telemetry already observed and the pace at which attacker tooling typically matures following disclosures of this severity.

## 6. Residual Risk (Post-Remediation)

**Low**, once an affected installation is upgraded to 8.5.12, 8.4.27, 8.3.36, or 8.2.35. Residual risk remains **High** for any installation still running PHP 7.3.0 or earlier end-of-life branches, which have no official fix from the PHP project, and **Medium** for 8.1/8.0/7.4 installations pending confirmation that an applicable unofficial distro/vendor backport has been applied.

## 7. Business Risk Translation (for Executive Audience)

This is not a niche framework bug, it is in the PHP language runtime itself, which underlies a large share of the production web, and attackers were already probing for it before a fix existed. The absence of a CISA KEV listing as of this report reflects catalog timing, not reduced severity, and should not be read as license to deprioritize patching.
