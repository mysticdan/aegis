# Aegis — Production backlog and Codex handoff

Authoritative design: [production plan](production-plan.md). All entries below start planned/unverified. Status vocabulary: PLANNED, IN_PROGRESS, BLOCKED, IMPLEMENTED (evidence attached), VERIFIED (independent review), MERGED. Do not mark completion from intent alone. Keep one bounded PR per work package; split further if needed.

## Active next task: BASE-01 — Restore engineering baseline and CI

Status: PLANNED. Prerequisite: planning commit on master. No other implementation is authorized by this task.

Skill routing: `release-verification` primary; `root-cause-investigation` only for actual failures. See [Codex collaboration protocol](codex-workflow.md) for all task IDs. Confirm the selected skill exists on the checked-out revision; read its SKILL.md explicitly if native discovery is unavailable. Report skill use and evidence without assuming activation.

Goal: restore trustworthy, credential-free build/test CI for current C23 source. Start from latest master, verify tree and CMake targets. Inspect historical CI where useful, but do not assume it still works.

Scope:
- Add .github/workflows/ci.yml (or equivalent) with pull_request and push to default branch, least-privilege token permissions, bounded timeouts and pinned action versions (prefer immutable verified SHAs).
- Use supported GCC/Clang and clean build directories; choose a Linux runner/compiler combination that actually supports the existing C23 flags.
- Run normal Release/Debug as appropriate and ASan/UBSan builds with BUILD_TESTING=ON, existing C/Python CTest suites, fail on zero tests or failing tests. Preserve existing hardening; explain sanitizer-specific compatibility decisions.
- Install only required build/test dependencies from trusted package sources. No provider credentials or live network model calls. Report compiler/dependency versions.
- Add/update short CONTRIBUTING.md and docs describing reproducible commands and CI matrix. Record baseline failures separately; minimal build/CI compatibility fixes only if necessary and justified. Avoid changing runtime behavior.
- Verify local builds/tests when environment permits; report unrun CI jobs as pending until GitHub evidence exists. Do not claim old CI success is current.

Acceptance:
- [ ] Workflow validates and triggers on PR/push, no unsafe pull_request_target execution.
- [ ] Normal and sanitizer suites run with supported GCC/Clang, nonzero tests and failure propagation.
- [ ] No existing tests or hardening silently removed/weakened.
- [ ] Reproduction steps, exact compiler versions, test counts and results recorded.
- [ ] Independent review and green required CI on PR head before merge.

Non-goals: security architecture refactor, sandbox, provider rewrite, daemon, swarm, license choice, release tag, deployment. If a real runtime bug blocks CI, document it and propose a separate scoped fix rather than hiding failure.

Deliverables: branch/PR, workflow and docs, test evidence, limitations and next recommended work. Do not merge yourself.

## Ordered backlog

| ID | Scope | Dependency | Acceptance evidence |
| --- | --- | --- | --- |
| BASE-01 | CI and reproducible baseline | Plan | See above |
| BASE-02 | SECURITY.md, changelog, schema/ABI inventory, ADRs, release process | BASE-01 | Docs match current code; license decision remains owner-owned |
| SEC-01 | Trusted config/workspace trust | BASE-01 | Workspace cannot broaden trusted policy, including mode presets |
| SEC-02 | Safe filesystem operations | SEC-01 | Dirfd/race/path/special-file tests |
| SEC-03 | Typed arguments and command execution | SEC-01 | Schema rejection, argv contract, no shell ambiguity |
| SEC-04 | Unified subprocess supervisor | SEC-03 | Bounded I/O, deadlines, descendant cleanup, checked limits |
| SEC-05 | OS sandbox backend | SEC-02, SEC-04 | Filesystem/network/process boundary tests, fail closed |
| SEC-06 | Identity, capability and action-bound approval | SEC-01, SEC-03 | Attenuation, replay/expiry/revocation and exact-action tests; durable approval groundwork |
| SEC-07 | Protected state/trace, credentials, effect intent | SEC-01, SEC-06 | Permissions, sink redaction, disk-full failure, unknown outcome |
| SEC-08 | Network and MCP hardening | SEC-04, SEC-05, SEC-06, SEC-07 | SSRF/egress tests, malicious server fixtures, common supervisor |
| SEC-09 | Security regression and fuzz qualification | SEC-01 through SEC-08 | Threat model, test evidence, no unresolved release-blocking findings |
| HAR-01 | Structured history and native tool protocol | SEC-09 | Provider fixtures and compatibility tests |
| HAR-02 | Streaming, retries, cancellation, rate budgets | HAR-01 | 429/5xx/malformed/cancel fixtures and bounded usage |
| HAR-03 | Context budgets, compaction, artifacts | HAR-01 | Fidelity and size bounds |
| HAR-04 | Trusted skills and scoped memory | HAR-03 | Provenance, install/permission/retention tests |
| HAR-05 | Eval baseline and quality suite | HAR-01 through HAR-04 | Mock and controlled live eval evidence |
| DUR-01 | Resumable agent step state machine | HAR-05 | State transition and old foreground compatibility tests |
| DUR-02 | Durable events, checkpoint, schema migrations | DUR-01, SEC-07 | Crash boundary/migration/replay tests |
| DUR-03 | Inbox/outbox, task attempts, reconciliation | DUR-02 | No unsafe replay; dedup and unknown outcomes |
| DAE-01 | Daemon, local IPC and service lifecycle | DUR-03 | Peer auth, restart, graceful shutdown |
| DAE-02 | Bounded concurrency, scheduling and quotas | DAE-01 | Race/cancel/fairness/limit tests |
| DAE-03 | Durable jobs, timers, misfire policy | DAE-02 | Reboot/timezone/overlap tests |
| API-01 | Authenticated versioned API and SSE | DAE-03 | Resource auth, idempotency, reconnect tests |
| API-02 | C/Python client contracts | API-01 | Contract and compatibility tests |
| GW-01 | Telegram private gateway | API-01, DAE-03 | Owner binding, durable dedup, outbox and attachment limits |
| GW-02 | Authenticated webhook and notifications | GW-01 | Trigger auth, retry, delivery and restart tests |
| GW-03 | WhatsApp eligibility review (optional) | GW-01 | Documented official policy/eligibility decision; implement only if allowed |
| MUL-01 | Agent lifecycle, supervisor, scoped contexts | DAE-02, SEC-06 | Spawn/join/cancel, failure isolation |
| MUL-02 | Durable mailbox, delegation and hierarchical budgets | MUL-01 | Scope, backpressure, deadlock and budget tests |
| SWM-01 | Task board, leases and dependencies | MUL-02 | Atomic claim, fencing, stale worker and cycle tests |
| SWM-02 | Workflow/fan-out/fan-in, artifact integration | SWM-01 | Bounded coordination, conflict handling, recovery |
| SWM-03 | Single-agent vs swarm evaluations | SWM-02 | Matched model/workload/budget results |
| OPS-01 | Coding/assistant/security/infra/research packs | GW-02, HAR-05, SWM-03 | Read-only telemetry, evidence, scoped permissions, E2E fixtures |
| OPS-02 | MCP conformance and operator tools | SEC-08, API-01 | Supported revision tests, revoke and diagnostics |
| REL-01 | Packaging, backup/restore, upgrade/rollback | OPS-01, OPS-02 | Clean host drills, SBOM and signed artifact design |
| REL-02 | Independent security, stress/fuzz/soak and beta | REL-01 | Mandatory production gates documented |
| REL-03 | v1.0 release decision | REL-02 | Owner GO/NO-GO; exact release SHA and evidence |
| DST-01+ | Authenticated remote workers (post-v1) | REL-03 | Separate partition, identity and distributed qualification |

Dependencies are minimum sequencing constraints, not a claim that later tasks are fully specified. Before each task, refine scope and acceptance criteria against latest merged code. Security-critical prerequisites can move earlier with documented decisions. No remote production exposure until relevant gates pass.

## Handoff template

Task ID / status:
Base SHA / implementation SHA / merged SHA:
PR:
Scope and non-goals:
Changed files and decisions:
Acceptance criteria and evidence:
Skills: name, path/revision, read/used, activation observed or unknown:
Acceptance gate status (PASS/FAIL/BLOCKED/NOT RUN/PENDING) and evidence per criterion:
Exact test commands / results / not run:
Security impact / unresolved findings:
Review decision and next task:

## Codex kickoff

Read AGENTS.md, the relevant sections of docs/production-plan.md, this backlog and docs/codex-workflow.md. Implement BASE-01 only, starting from the latest master. Use release-verification, with root-cause-investigation only for actual failures. Produce a reviewable PR; preserve existing behavior and security constraints. Run applicable tests, report evidence and blockers, and stop after the scoped task. Do not implement subsequent tasks, merge, choose a license, or tag a release.
