---
name: adp-completion
description: Verify feature or scoped change completion against acceptance, independent review, evidence, and reconciled documentation.
---

# Feature completion

Read scope, requirements, plan when applicable, acceptance criteria, current docs, candidate revision/diff, target branch, and evidence. Follow the shared [workflow](../../adp/development.md). Release preparation and release-readiness requests use [adp-release](../adp-release/SKILL.md), which owns release qualification.

1. Map acceptance criteria to implemented behavior and meaningful checks. Verify affected design, architecture, and overview describe the implemented portion, and check [source agreement](../../adp/development.md#acceptance-and-evidence), including code comments and examples. List missing work and discrepancies.
2. Inspect the final diff for temporary scripts, probes, debug output, and fixtures, and for code the change made unused. Remove them after checking callers, retain required evidence, and rerun checks affected by the removal.
3. Verify applicable project testing/security gates and independent reviews on the candidate. Apply the shared review requirements; do not self-certify missing independent review or count failed/unavailable required checks as passes.
4. Verify per-scope documentation reconciliation. Resolve gaps and apply the shared [plan cleanup](../../adp/development.md#plan-cleanup), including completed-file removal and unfinished-work retention.
5. Stop temporary servers, watchers, workers, and containers started for the task through their normal shutdown path, and verify they exited. Report any left running by agreement or after a failed cleanup.
6. Report feature ready or blocked with candidate, acceptance results, commands/results, reviews, failures/retries, unavailable checks, environment limits, and remaining work.

Stop at the authorized step boundary. Readiness does not authorize another roadmap item, commit, PR, merge, publication, or deployment. Git delivery uses [adp-git](../adp-git/SKILL.md); source/local checks do not establish deployed behavior.
