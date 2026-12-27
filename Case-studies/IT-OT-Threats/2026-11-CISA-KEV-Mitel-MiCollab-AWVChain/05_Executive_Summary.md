# Executive Summary: Mitel MiCollab Collaboration Platform — Critical Vulnerability Chain

## The Situation, In Plain English

Mitel, the maker of the MiCollab unified-communications platform used for company phone systems, video conferencing, and messaging, disclosed five security flaws in the part of the product that handles audio/web/video conferencing. The U.S. government's cybersecurity agency (CISA) confirmed on November 25 that all five are already being actively exploited by attackers — this is not a theoretical risk.

Mitel itself warns that these five flaws are most dangerous when chained together: an attacker with no valid login and no user interaction required can go from "uploading a file to the system" to "running their own commands on the server" in a single automated attack sequence. The most severe single flaw in the chain scores the maximum possible severity rating (10 out of 10).

## Why This Matters to Us

If we run MiCollab for phone, video, or messaging — particularly if the conferencing portion is reachable from the internet (which it usually needs to be, so outside participants can join meetings) — this is a direct, confirmed, active threat to that system today, not a future "someday" risk.

Because collaboration platforms like this typically have trusted connections into phone systems and company directories, a successful attack here is not just "our video conferencing goes down." It is a potential foothold into a wider slice of the company's communications infrastructure.

## What the Government Is Requiring

CISA has set a hard deadline: federal agencies — and, as a strong practical benchmark for the private sector, anyone following CISA guidance — must apply mitigations for the three most severe of these five flaws by **November 28, 2026**, and the remaining two by **December 9, 2026**.

## Immediate Ask

Confirm our MiCollab version and AWV conferencing configuration today. If we are on an affected version (10.3.0.18 or earlier) and have not yet applied Mitel's patch, this should be treated as a same-week priority, with temporary restriction of external AWV access if patching cannot happen immediately.

## Bottom Line

This is a confirmed, government-flagged, actively-exploited vulnerability chain in widely deployed business communications software, with the most severe component rated at the maximum possible severity. It belongs at the top of this week's remediation queue alongside the other critical findings in this report.
