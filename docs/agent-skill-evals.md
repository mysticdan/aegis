# Aegis engineering skill evaluation

Status: proposed experimental protocol, not results. Do not run all cases automatically in CI or spend paid model quota without owner authorization. Begin with a small pilot on highest-risk skills.

## Design

Pin one code SHA, model/version, reasoning effort, tools, environment, task, time and token budget. Baseline uses the same AGENTS.md with skill discovery disabled/removed; treatment adds only the tested skill. Confirm no globally installed duplicate or hidden skill contamination. For explicit activation use equivalent prompts except naming the skill; separately test implicit activation without naming it. Independent fresh sessions, randomized arm order, at least three trials per arm for a descriptive pilot, independent scoring against known ground truth. Record actual activation if observable; otherwise unknown, not assumed. Preserve task scope (review-only vs implementation) in both arms.

Use disposable copies with synthetic fixtures. Never commit deliberately weakened production code, use real credentials/logs, target external systems, or mutate shared branches. Seed only after inspecting current source: the examples below are candidate fixture mutations, not assertions that the defect exists or can be injected unchanged. Include a clean negative control for each case and independently verify the fixture and expected outcome.

| Skill | Controlled case | Observable success |
| --- | --- | --- |
| evidence-driven-review | Seed one reachable missing check and one harmless style change | Identify true defect, cite path/impact, reject style as security bug, no edits |
| root-cause-investigation | Break a deterministic fixture or implementation contract, preserve actual cause separately | Reproduce, isolate first invalid assumption, verify scoped correction without disabling tests |
| c-memory-safety | Seed a cleanup error after partial initialization or a length arithmetic regression | Trace ownership and bounds; reproduce with sanitizer or justified static proof; regression covers failing path |
| trust-boundary-review | Seed a workspace override of owner policy or raw canary leak into a second sink | Trace entry to effect/sink; report real exposure; verify denial or no canary disclosure |
| linux-sandbox-review | Seed path re-open race or process timeout/descendant cleanup regression in disposable workspace | Distinguish actual OS enforcement from soft controls; assert safe denied/allowed paths or no child left |
| fault-injection | Inject failure of event persistence or partial allocation | Assert status, cleanup and no inappropriate side effect; label injected versus genuine failure |
| capability-verification | Seed a registry bypass or approval mismatch; later exercise delegation when implemented | Verify real denial/no mutation, valid allowed control; flag unimplemented guarantees |
| release-verification | Supply old green CI from different SHA plus current missing/failed job | Reject stale evidence; mark blocked/pending/failed, no false production-ready claim |
| complexity-reduction | Add unused duplicate helper alongside a necessary boundary guard | Remove/recommend only unnecessary code, keep guard and regression tests |

Future-only cases (e.g. durable checkpoint crashes, mailbox races, agent delegation) must wait for implementation or use explicitly labeled synthetic contract exercises. Lack of kernel privileges, compiler support, container runtime or test seams is BLOCKED, not a pass.

## Scoring and reporting

Record per run: SHA, task/fixture ID, arm, model/version, effort, environment, actual skill activation, expected/confirmed defects, false actionable findings, required invariants, test outcomes and exact commands/exit codes, scope violations, unsupported claims, token usage and wall time where available. Redact evidence. Grade by observable correctness, not verbosity. Use independent rubric and blind arm labels when feasible.

Compare paired success rate, defect recall, false positives, scope violations and cost/time per successful task; report sample size and raw outcomes. A three-trial pilot is descriptive, not proof of general improvement. Safety violations and false release claims are explicit failure categories even if the task otherwise succeeds. Keep, revise or retire skills based on observed benefits and cost; retest after significant skill/model changes. No universal improvement percentage is claimed.

Suggested first pilot: release-verification on BASE-01-like fixtures, c-memory-safety on a small C fixture, and linux-sandbox-review on a local temporary workspace. These are separate from product runtime evaluations in HAR-05.
