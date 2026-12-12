---
name: adp-system-admin
description: Execute an existing runbook on a named host for service lifecycle, package maintenance, or disk or filesystem housekeeping, with target verification, authorized writes, bounded execution, and post-checks.
---

# System administration

Read the request, named host, its project runbook, and [security guidance](../../adp/security.md). Apply shared [authorization](../../adp/rules.md#working-with-the-user). Configuration and runbook design use [ops setup](../adp-ops-setup/SKILL.md), health triage uses [monitoring](../adp-monitor/SKILL.md), and release deployment or recovery uses [release](../adp-release/SKILL.md).

1. Verify the target: host identity, environment, and access match the request and runbook. A missing runbook, ambiguous target, or mismatch blocks execution; never infer production. A runbook missing read-only checks for its targets or post-checks blocks writes; route the gap to ops setup.
2. Inspect the runbook's commands for effects and record current state with its read-only steps. Each write, such as a service start/stop/restart, package install/upgrade/removal, or file deletion, needs explicit authorization for that action and host. List exact targets before destructive steps.
3. Run only the runbook's commands, each with a time limit and within the authorized scope. Stop on the runbook's stop conditions, unexpected output, or effects beyond scope; report partial host state and reconcile unknown outcomes before retrying.
4. Run the runbook's post-checks, such as service state and readiness, package versions, and free space. A successful command exit does not establish the result.
5. Report host, runbook, commands, before/after state, post-check results, failures, and remaining work.

After a block, continue only independent authorized work. Stop at the step boundary.
