# Codex collaboration protocol

This is the development workflow for Aegis, not a product runtime feature. The [production plan](production-plan.md) defines architecture and release gates; the [backlog](production-backlog.md) defines scope and dependencies; [agent-skills.md](agent-skills.md) defines the available procedures. AGENTS.md governs all work. Keep one source of truth per concern.

## Roles and cycle

Owner selects the task, authorizes paid evaluations and release/merge decisions. ChatGPT acts as planning and independent review assistant when invoked, not an always-on coordinator. Codex implements a bounded task and reports evidence. GitHub is the durable shared context. No assumption of shared chat memory, automatic task dispatch, or automatic independent review.

1. **Prepare:** inspect latest master, open PRs, prerequisites and CI. Select one backlog ID and expected invariants, primary skill, optional conditional companion, files/contracts, non-goals and acceptance evidence. Do not start duplicate or dependent work against an unmerged baseline.
2. **Implement:** start a fresh Codex task on latest master (or explicitly pinned approved base); read AGENTS.md, selected backlog section, relevant design sections and selected skill body. Inspect actual code. Reproduce existing failure when applicable, make a minimal coherent change, add regression coverage and execute applicable checks. Report partial completion honestly; stop at the task boundary.
3. **Handoff:** open one reviewable PR with task ID, exact base/head SHA, skills actually read/used, test commands and results, known limitations and acceptance ledger. Keep sensitive evidence out of public logs. If skill auto-discovery is unavailable, read the repository SKILL.md directly; distinguish explicit manual use from observed native activation.
4. **Independent review:** ChatGPT or a separate reviewer inspects exact head diff, relevant unchanged callers and test assertions; use evidence-driven-review plus one domain skill if needed. Classify findings by severity, confidence and reachability. Check CI jobs and exact revision; pending or unavailable evidence stays pending. Do not implement on a review-only request.
5. **Repair:** return confirmed findings to Codex on the same PR branch, with finding IDs and expected regressions. Use root-cause-investigation when failure diagnosis is required. Re-review changed head; previous review and CI evidence do not automatically transfer.
6. **Merge:** owner decides after applicable gates pass. Record merged SHA and actual evidence in backlog/handoff, then select the next task. Do not self-approve, force-push, or automatically merge. Branch protection is a recommended owner-controlled follow-up, not an assumed active control.

## Skill routing by backlog

Use one primary and at most one companion by default, chosen for the actual affected boundary; the companion is conditional, not a mandatory second review. For independent review, evidence-driven-review is primary and a relevant implementation skill can be the companion. Do not preload every SKILL.md. Root-cause-investigation is for observed failures, not speculative patching; complexity-reduction is for concrete unnecessary complexity, not permission to remove security guards.

| Work package | Primary skill | Conditional companion / focus |
| --- | --- | --- |
| BASE-01, BASE-02 | release-verification | root-cause-investigation for actual failures |
| SEC-01 | trust-boundary-review | capability-verification |
| SEC-02 | linux-sandbox-review | c-memory-safety |
| SEC-03 | capability-verification | c-memory-safety |
| SEC-04, SEC-05 | linux-sandbox-review | fault-injection |
| SEC-06 | capability-verification | trust-boundary-review |
| SEC-07 | trust-boundary-review | fault-injection |
| SEC-08 | trust-boundary-review | linux-sandbox-review for subprocess, capability-verification for grants (choose one) |
| SEC-09 | fault-injection | evidence-driven-review |
| HAR-01 | c-memory-safety | trust-boundary-review for model protocol |
| HAR-02 | fault-injection | c-memory-safety |
| HAR-03 | c-memory-safety | trust-boundary-review |
| HAR-04 | trust-boundary-review | capability-verification |
| HAR-05 | evidence-driven-review | release-verification for evidence integrity |
| DUR-01, DUR-02, DUR-03 | fault-injection | c-memory-safety or trust-boundary-review (choose one) |
| DAE-01 | linux-sandbox-review | trust-boundary-review |
| DAE-02, DAE-03 | fault-injection | c-memory-safety |
| API-01, API-02 | trust-boundary-review | capability-verification or c-memory-safety (choose one) |
| GW-01, GW-02, GW-03 | trust-boundary-review | capability-verification |
| MUL-01 | c-memory-safety | fault-injection |
| MUL-02 | capability-verification | fault-injection |
| SWM-01 | fault-injection | c-memory-safety |
| SWM-02 | complexity-reduction | fault-injection |
| SWM-03 | evidence-driven-review | release-verification |
| OPS-01, OPS-02 | trust-boundary-review | capability-verification |
| REL-01, REL-03 | release-verification | evidence-driven-review |
| REL-02 | release-verification | fault-injection for targeted tests |
| DST-01+ | trust-boundary-review | fault-injection |

These are defaults, not claims that the nine current skills fully cover future concurrency, protocol, distributed, context or evaluation contracts. Apply the backlog and subsystem specifications even if a dedicated skill is absent. Add or revise a skill only after concrete recurring gaps warrant it, in separately reviewed work; no automatic skill installation or runtime expansion. Do not let the coding agent modify its own instructions to make a task pass.

## Task sizing and evidence

Prefer one independently testable contract per PR. Split a package when it spans distinct trust boundaries, requires unrelated subsystem refactors, or cannot be reviewed/tested within the available session budget. Keep security prerequisites together when splitting would introduce an unsafe intermediate state. Avoid arbitrary line-count limits. For dependency-independent tasks only, parallelize after owner authorization using isolated branches and explicit integration order. Never parallelize edits to the same security invariant without coordination.

Use deterministic mock fixtures, focused tests while iterating, then the affected regression suites and required CI. Do not repeat broad audits on each small patch; use independent milestone qualification for cross-cutting risks. Expensive fuzz/soak/live-model and skill evaluation runs require owner-authorized resources. Required gates remain mandatory regardless of quota. Record cost/time/token usage only if actually observable.

For every acceptance criterion record PASS, FAIL, BLOCKED, NOT RUN or PENDING and a command/exit status or evidence URL anchored to exact SHA. A local pass is not a CI pass. A skill's presence is not activation, and activation is not proof of effectiveness. Record skill name, path/revision, read/used status and activation observed/unknown. Skill-assisted self-review is not independent verification.

Use the existing [skill evaluation protocol](agent-skill-evals.md) for optional controlled pilots. Keep skill evaluation distinct from HAR-05 product quality and release tests. No numerical productivity/security claims until measured. Review skill changes like engineering changes; retain, refine or retire based on observed behavior and cost.

## Short task prompts

Implementation:
> Implement BASE-01 only from latest master. Follow AGENTS.md, production-backlog.md and codex-workflow.md. Use release-verification; use root-cause-investigation only if a failure occurs. Open a scoped PR with acceptance evidence and skill-use report. Do not merge or proceed to the next task.

Review:
> Review PR #N at its exact head against TASK-ID. Use evidence-driven-review and the relevant domain skill. Inspect actual code, tests and CI. Report actionable findings and gate status. Review only.

Repair:
> Fix confirmed findings F-01 and F-02 from the review of PR #N on its existing branch. Reproduce where feasible, add focused regressions, rerun affected checks and report new head SHA. Do not expand scope.

The owner starts Codex tasks in the available Codex client. These prompts are handoffs, not task-launch automation.
