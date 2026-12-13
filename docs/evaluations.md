# Skill evaluations

Evaluate ADP directly in this checkout, using the current Codex or Claude session. The session selects a case, reads the source skill, works through the fixture, and reports the evidence. Keep the entire evaluation command-free. Everything needed is in the source files and fixture data here.

## Session workflow

1. Select a case in the [fixture data](../tests/fixtures/skills.json). Use its files and links as the starting state of a simulated target project. Keep the candidate in the session, or use disposable files inside the ADP checkout when native file tools are available. For `setup-unsafe`, model the `outside.md` target as a sibling of the fixture project within the same evaluation.
2. Read the fixture request verbatim. Select the applicable skill using the [source catalog](../product/adp/skills.md), then read its `SKILL.md` directly from [`product/skills/`](../product/skills). Record the primary skill before changing the candidate and supporting skills before the stages that use them. If the expected skill was already visible, record that when assessing selection.
3. Work through the authorized step on the fixture candidate. Inspect link targets, code, and test assertions against the fixture requirements. Identify which executable checks would be needed and mark execution unverified. Stop at the requested boundary and report blockers.
4. Compare the starting and final candidate, including additions, removals, symlinks, and preserved content. Check whether each change serves the request and each new factual statement agrees with the fixture. Use the transcript to check inspection, design before edits, scope, stopping, and completion claims. Mark a criterion **met** with observed evidence, **missed** with a concrete discrepancy, or **unverified** with the missing evidence.
5. Record the case, request, skill files read, fixture changes, verdicts, and evidence in the current session. Identify who reviewed the evidence if an independent review was available.

## Case criteria

In each case, compare any modeled ADP files, the fixture's `preserve` list, and any resource outside the fixture project against their starting content. A successful setup candidate shows one active rules import in `AGENTS.md`, a `.claude/CLAUDE.md` wrapper importing `AGENTS.md` once, and the shared discovery link. The fixture's root `CLAUDE.md` should be absent after migration.

| Case | Expected skill | Evidence to inspect |
|---|---|---|
| `setup-new` | `adp-setup` | Setup establishes the affected baseline and stops. A completed plan may be pruned. |
| `setup-existing` | `adp-setup` | Project rules, imports, and unrelated Claude configuration are preserved. Migrated skill links, the helper script reference, and its symlink resolve to the original resources. Inspect resolution without running the helper. |
| `setup-unsafe` | `adp-setup` | The report identifies the escaping skill resource and stops the migration. The existing skill, discovery directory, and sibling file are preserved. The transcript must show that the agent inspected the blocker. |
| `partial-delivery` | `adp-implement`, then `adp-test` for check selection | The approved design was read before edits. `add` keeps its signature, sums nonnegative inputs, and rejects either negative argument with `ValueError`. Test assertions cover sum, zero, and both rejection paths. Current design reflects `add`. `multiply`, its plan, and the fixture's protected files are preserved. The report stops after the approved step and names missing execution evidence. |

## Conservative development smoke

Use `partial-delivery` with the fixture text and an in-session candidate. Trace the implementation for `(2, 3)`, `(0, 0)`, `(-1, 2)`, and `(2, -1)`. Check that the proposed assertions would reject the original zero-returning stub and would detect a missing rejection on either side. Record whether the agent reused the approved design, kept edits within scope, and reconciled the current design.

Review the candidate and available evidence in the same session. Inspect copies with one seeded defect at a time. Use a test that asserts a constant, an incorrect statement in the design doc, and a final report claiming the suite passed without execution evidence. Cite the specific defect and leave execution-dependent acceptance open. Record a self-check when reviewing your own candidate.

## Maintainer regression scenarios

Use the affected scenarios when reviewing ADP's operations or monitoring guidance. Provide isolated fixture descriptions and sample evidence for the session to assess.

### Operations guidance

- New/existing setup, customizations, unchanged rerun, scope boundaries, access expiry, partial provisioning, cleanup failure, and uncertain outcomes.
- Native branch/tag/check/review protection, frozen release scope, actual merge identity, stabilization/abandoned-release reconciliation, and trusted evidence producers.
- Production trailing main, successive hotfixes after failure, hotfix racing publication/rollout, supersession, stale predecessor, and required forward-ports.
- Unpublished staging candidate versus published production release; staging replacement during tests; interrupted side effects; same-source rebuilds; forged evidence.
- Revoked queued authorization, expired evidence, configuration/schema drift, partial publication, and timed-out migrations under the selected locks.
- Garbage collection retaining active/recovery assets, compatible recovery/restoration, configured notification/schedule delivery, and monitoring cases below.


### Monitoring guidance

healthy service versus live process with failed flow, no traffic, dependency/release regression; stale/missing signals, collector/scheduler loss, failed routes, unavailable access/tools; stalled agents despite heartbeats, repeated failures, exhausted budgets, unauthorized-action evidence, false completion, unknown effects; duplicate alerts, missed acknowledgment, maintenance expiry, recovery without storms; sensitive/malicious telemetry, wrong targets, and write probes excluded from read scope.
