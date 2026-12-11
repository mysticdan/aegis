# Aegis — Production Engineering Master Plan

Status: accepted planning direction; implementation and qualification pending.
Baseline: master at 70ba72d6aaff61950ec724a55144fca36e251a4c (source version 0.1.0).
This document supersedes future priorities in [the original roadmap](roadmap.md), but does not invalidate its detailed technical notes. No feature or release gate described here is assumed implemented or passed.

## 1. Mission and production envelope

Aegis is a lightweight, security-first, model-agnostic general-purpose agent harness and swarm execution runtime written in C. It should support coding, research, personal assistance, infrastructure operations and defensive security investigations through one reusable runtime.

First production target: self-hosted, Linux-first, single-owner, single-node operation on modest hardware, including a dedicated always-on host. Trusted owner does not imply trusted model output, workspace, tools, messages or telemetry. Multiple agents and sessions are supported within explicit scopes. Distributed workers and mutually untrusted tenant hosting are separate future qualification targets.

Provide four composable execution modes: single agent (default), hierarchical delegation, stateful workflow, dynamic collaborative swarm. Use the smallest useful coordination mechanism; measure quality and cost before selecting swarm by default. Aegis is infrastructure, not an opinionated collection of hardcoded agent roles.

Interfaces: CLI/TUI, local IPC, versioned HTTP API and SDK, Telegram, authenticated webhooks, scheduled and event-triggered jobs. WhatsApp is conditional on verified official platform eligibility and terms; no unofficial session scraping or account automation. Other channels are optional. Remote access requires a running host and connectivity.

Non-goals for v1: custom inference engine, custom container runtime, distributed consensus, mandatory Kubernetes/Kafka/Redis/vector database, unbounded autonomous execution, arbitrary privileged shell on monitored systems, hostile multi-tenant hosting.

## 2. Baseline and blockers

Verified repository baseline: CLI-only, six provider selectors including mock, five profiles, twenty registered tools, synchronous bounded agent loop, SQLite sessions/events/reminders, JSONL traces, replay/inspect/eval, basic MCP client and soft POSIX controls. Native tool-call normalization already exists; improve it rather than invent a second protocol. The existing public headers and static libraries are useful foundations.

Source inspection: src/core/runtime.c opens workspace-relative state and trace and invokes aegis_agent_run synchronously. src/core/agent.c uses terminal approval, records events without reliably propagating persistence errors and accepts partially typed arguments. Reminder persistence is not actual scheduling. No streaming or persistent daemon/gateway is documented. HEAD tree has no workflow files; historical successful CI at 33371786a1c7e7d6a5aec4ac30e71e04190f86d6 is not HEAD evidence. No published release, license or protected default branch was observed. No new build, exploit reproduction, load test or dynamic security audit has been performed for this plan.

Priority security hypotheses to verify and fix before exposing the runtime:
- Workspace-local config and mode preset override trusted security decisions (src/cli/cli.c).
- Soft process controls do not confine hostile code, filesystem or network (src/tools/tool_process.c).
- Shell strings and broad allowlists allow indirect code execution; tests/builds are executable workloads (src/tools/shell/command_policy.c).
- Check-then-open path handling has race and special-file risks (src/tools/tool_path.c and file tools).
- Approval must bind exact action and arguments, not just tool name (src/core/agent.c).
- Local MCP server registration and execution may bypass normal process controls (src/tools/mcp/).
- State and trace sinks need consistent secret handling, access control and durability; do not ignore failed writes (src/core/agent.c, runtime.c, state_sqlite.c).
- Process deadlines, descendants, input backpressure, resource limits and cancellation need unified enforcement.
- Validate strict schemas, duplicates, types, sizes and depth before executing effects.

These are static review findings and hypotheses, not claims of demonstrated exploits. Recheck against the implementation commit before changing behavior. Current baseline is NO-GO for unrestricted production or remote autonomous execution.

## 3. Architecture and invariants

Start with a modular monolith, not microservices. Keep C23/CMake, libcurl, cJSON with strict validation and SQLite. Reuse existing code and contracts; evolve incrementally.

    CLI / SDK / Telegram / HTTP / webhook / timer
                  |
       Gateway: authenticate, normalize, admit
                  |
       Control plane (trusted)
       agent harness | lifecycle + scheduler | mailbox
       state + artifacts | policy + approval | budgets
                  |
       Capability broker: validate, authorize, audit
                  |
       Execution plane: supervised isolated workers
       local tools | MCP | external service adapters
                  |
       Linux / external systems

Six core mechanisms: agent, executor, scheduler, mailbox, state, policy. Observability, evaluation, provider adapters and context management cross these boundaries. No gateway-specific agent loop. Keep channel details out of the core. Separate logical agent identity from physical worker execution and do not assume one permanent thread per agent.

Use bounded queues and POSIX worker pools first; add epoll/libcurl multi only when needed. Initialize process-global libraries once, document ownership and thread safety. Avoid unsafe post-fork behavior in a multithreaded daemon; prefer a dedicated spawn supervisor or a suitable spawn backend. Unix domain socket with peer credentials for local API, dedicated unprivileged systemd service, private network access by default. HTTP server library and sandbox backend selection require ADR and security/dependency review; no custom HTTP/TLS stack. C ABI evolves with opaque handles, explicit ownership, versioning and compatibility tests. Python SDK first as an API client, Go/TypeScript later if useful.

## 4. Harness quality

Normalize structured conversation and tool call/result IDs across providers; preserve existing provider compatibility. Bounded streaming and cancellation, response/error validation, timeouts and classified retry with jitter, Retry-After and rate/concurrency limits. Never blindly retry ambiguous effects. Model routing remains explicit and budget-aware; no undisclosed provider changes.

Context builder distinguishes trusted policy/instructions from untrusted workspace files, logs, web and tool output. Maintain token budgets, deterministic compaction contracts, provenance, artifact references, bounded tool output, meaningful error feedback and task completion criteria. Compaction is not a security boundary.

Memory: private working state, scoped persistent memory, explicit shared artifacts; owner inspect/edit/delete, retention, provenance and access checks. Start with SQLite metadata/FTS if available, not mandatory embeddings. Skills: trusted discovery, versioned SKILL.md manifests, progressive loading, explicit install/enable and no implicit permission grant. Never trust instructions from a project or memory as authority to expand permissions.

## 5. Durable execution

Move from synchronous session runner toward resumable agent steps. Preserve a compatible foreground wrapper. Separate session, run, task, agent, invocation and job IDs. States include CREATED, RUNNABLE, RUNNING, WAITING_IO, WAITING_APPROVAL, WAITING_AGENT, SUCCEEDED, FAILED, CANCELLED; interrupted/unknown outcomes must be explicit. Validate transitions; avoid holding DB locks across inference or tool calls.

SQLite on local protected storage is authoritative, JSONL a diagnostic export; use WAL where suitable, explicit transactions, foreign keys, busy handling, controlled writer concurrency, schema migrations, tested backup/restore. Store outside mutable agent workspaces with restrictive permissions. Logical entities: principals/channel bindings, sessions/messages, runs/agents/checkpoints/events, tasks/dependencies/attempts, jobs/executions, inbox/outbox/mailbox, approvals/invocations/grants, resource usage/budgets, artifacts and migrations. Add only as required.

Persist accepted work before acknowledging. Record action intent, authorization and bound approval durably before side effects; revalidate policy before execution. Record result then publish completion. A crash between external effect and outcome persistence yields OUTCOME_UNKNOWN, not automatic replay. Use idempotency keys when supported, reconciliation or operator resolution otherwise. Do not promise exactly-once external effects. Read-only replay is default. Protected audit failure blocks sensitive new effects. Test disk full, partial writes, crash boundaries, migrations and restore. Keep secrets out of all sinks including exceptions, traces, state, stdout and exports; define retention and redaction limitations.

## 6. Security architecture

Default-deny and least privilege. Trusted owner config resides outside untrusted workspace; workspace settings may narrow but never expand authority. Profiles describe behavior, not authorization. Bind effective capabilities to authenticated principal, agent, run, tool, resource, limits, expiry and delegation rights. Child grants cannot exceed delegable parent authority; revoke and revalidate before use. Start with simple roles and resource-scoped capabilities, add conditional attributes when needed.

All effects pass through the same policy and execution broker, including file, Git, shell, tests, HTTP, MCP, notifications and agent-control tools. Strict typed JSON validation; reject unknown/duplicate keys, wrong types, oversized/deep payloads. Use argv rather than shell by default; builds and tests require isolation even when command names are allowlisted.

Linux filesystem: dirfd-relative operations, openat2 constraints where available, safe handling of symlinks, hardlinks, special files, atomic writes and race tests. Separate protected runtime state and credentials from workspaces. Sandbox: no_new_privs, mount/user/PID/network isolation, Landlock, seccomp and cgroups v2 as appropriate, capability detection and documented threat model. Evaluate bubblewrap or another maintained backend first. No silent weaker fallback: reject workloads requiring unavailable isolation. Containers share the kernel; VM backend for workloads requiring stronger isolation. No root daemon or arbitrary privileged agent shell.

Unified supervisor: process and descendant cleanup, bounded stdin/stdout/stderr, close inherited descriptors, checked resource limits, monotonic deadlines, cancellation, pidfd/cgroups where supported. Network default-deny for tools; distinct provider and tool egress; endpoint allowlists, SSRF/private-network controls, redirect and DNS revalidation, TLS verification. Credential references/broker; do not pass provider secrets into workers.

Durable approval: bind owner identity, agent, run, invocation, canonical arguments, target, policy revision, expiry and single-use nonce. Changed action invalidates approval. Recheck on execution; fail closed on expired, replayed or revoked approval. High-risk remote actions require trusted local or step-up authenticated confirmation. Logs/messages/attachments/MCP/tool output are untrusted data, not instructions. Memory poisoning, goal hijacking, privilege escalation, prompt injection, insecure inter-agent communication, denial of service and cascading failures must be tested.

MCP: trusted registration, explicit tool-policy mapping, bounded protocol parsing, supervised stdio and HTTP, negotiation of supported revision and capabilities, lifecycle, cancellation, per-server limits, conformance and malicious-server fixtures. Do not assume all revisions have identical session semantics. External plugin processes via IPC by default; native in-process modules are trusted code.

## 7. Daemon, gateways and scheduling

Always-on aegisd (or daemon subcommand) supervised by systemd; idle waits for events, not continuous model inference. Graceful stop, startup recovery, health/readiness, bounded admission, worker supervision, safe config reload, operator pause/kill/revoke, logs and metrics. Use Unix socket for local client, authenticated HTTP/SSE for remote client. Do not expose unauthenticated services or privileged admin endpoints.

Proposed versioned API: POST /v1/sessions, POST /v1/runs, GET /v1/runs/{id}, GET /v1/runs/{id}/events (SSE), POST /v1/runs/{id}/cancel, POST /v1/approvals/{id}/resolve, GET /v1/agents, POST /v1/tasks, POST /v1/jobs, /healthz and /readyz. Async submission returns durable run ID. Resource-level authorization, idempotency, input limits, stable errors and schemas, reconnect/resume cursors. SDK uses same policy and state semantics, no duplicate runtime.

Telegram first: official Bot API long polling, immutable owner user/chat ID allowlist, private chat binding, durable deduplicated inbox before offset advance, bounded attachments, session routing, reliable outbox and explicit ambiguous delivery handling. Webhook mode uses secret verification. Telegram has finite update retention; not a persistence layer. WhatsApp official Cloud API only if use case, regional terms and business eligibility permit; verify at implementation time, including webhook signatures, consent/templates and conversation windows. Not a v1 blocker. No unofficial WhatsApp clients.

Scheduler: durable one-time and recurring jobs, IANA timezone, UTC instants, misfire/overlap policies, leases, deduplication, retries, cancellation, webhook and task-completion triggers. Restart must not silently lose accepted work. Notification permissions and destination scope explicit.

## 8. Multi-agent and swarm runtime

Composable lifecycle primitives: spawn, join, cancel, send, receive; submit, claim, complete, cancel task; checkpoint/restore; capability checks and budget reserve/reconcile. Expose controlled agent tools for delegation, messaging, task creation, artifact publication and cancellation. Independent context and credentials, scoped message routing, durable bounded mailboxes, backpressure and supervision. Parent-child cancellation, no unbounded spawning, no privilege expansion. Waiting parents must not monopolize worker slots or cause pool deadlock.

Start with local concurrent agents, then durable task board with atomic claims, leases, heartbeat, fencing/attempt IDs, dependencies, retry classification, artifact ownership and failure propagation. Reject dependency cycles for task DAGs; explicit bounded loops only for workflow state machine. Planner-worker and optional verifier are examples, not required topology. Coding workers have isolated workspaces/worktrees; integrate patches through review and tests, not shared concurrent writes.

Global and hierarchical budget reservations before provider calls; reconcile usage, conservative treatment of uncertain usage, cap tool processes, mailbox bytes, fan-out, depth, deadlines and task counts. Default single agent. Evaluate matched task/model/budget comparisons against swarm.

Initial proposed personal-host limits (not measured): 2 concurrent inference calls, 4 active agents/run, 8 total agents/run, depth 2, 2 local tool workers, 100 pending tasks, 100k tokens/run, $1/run, 30 minute run deadline, 60 second tool timeout, 512 MiB shell worker memory; explicit workload-specific overrides within owner policy. No guarantee on external provider billing; reserve conservatively and stop when usage cannot be bounded.

Remote workers after v1: authenticated node identity, mTLS, leases/fencing, partition handling, scoped credentials, artifact integrity and revocation. Coordinator owns SQLite; never share WAL database across hosts via network filesystem. Consider other storage only with demonstrated need.

## 9. Milestones and exit criteria

Each milestone is a sequence of small reviewable PRs; see [task backlog](production-backlog.md). Version numbers are planning labels, not released artifacts. No milestone closes merely because files exist.

| Target | Scope | Exit criteria |
| --- | --- | --- |
| 0.1.1 | Engineering baseline | Restored GCC/Clang CI, normal and sanitizer suites on exact commit; build instructions, security/contribution docs, version contracts and owner license decision tracked |
| 0.2.0 | Security foundation | Trusted config, typed execution, secure filesystem, isolated supervisor, capabilities, action-bound approval, protected storage, network/MCP hardening; adversarial tests pass declared boundary |
| 0.3.0 | Advanced harness | Structured history, provider streaming, retries, compaction, trusted skills, scoped memory; controlled real-model and mock evals versus baseline |
| 0.4.0 | Durable execution | Resumable steps, normalized messages, durable intent/outcome, migrations, inbox/outbox; injected crash tests, no unsafe automatic replay |
| 0.5.0 | Persistent daemon | Bounded concurrency, local IPC, scheduling, systemd, restart/cancellation and worker cleanup tests |
| 0.6.0 | App server/SDK | Authenticated API, SSE, async approvals, stable client contracts and C/Python SDK; resource isolation and idempotent submission tests |
| 0.7.0 | Personal gateway beta | Telegram, notifications, attachments, webhook, jobs; accepted tasks survive reboot and results route only to owner |
| 0.8.0 | Multi-agent | Lifecycle, per-agent context, mailbox, delegation, supervision, hierarchical quotas; failure/cancellation and attenuation tests |
| 0.9.0 | Swarm beta | Durable task board, dynamic fan-out/in, workflow execution, artifacts, safe integration; matched quality/cost evaluation |
| 0.10.0 | Operational integrations | Coding, security, infra, research and assistant packs with scoped access, fixtures and opt-in live tests; mature MCP |
| 1.0.0-rc | Qualification | Feature freeze, security review, benchmark, soak, daily-use beta, backup/upgrade/rollback drills |
| 1.0.0 | Personal production | All mandatory gates evidenced on release candidate; signed artifacts and operator docs |
| 1.x | Distributed workers | Separate multi-node protocol, resource accounting, partitions and qualification; no implied multi-tenant guarantee |

Security prerequisites may require durable approval/state foundations earlier than the full durability milestone. Do not defer security-critical persistence or identity to later phases. Keep remote gateway disabled until relevant security and recovery gates are satisfied. Milestones may be reordered with explicit ADR and owner approval, not silently.

## 10. Qualification and operations

Mandatory tests: unit, integration, CLI/API/gateway E2E, GCC/Clang, ASan/LSan/UBSan, separate TSan build once concurrency exists, fuzz action/config/path/MCP/event parsers, OOM/disk-full/network/provider fault injection, cancellation/descendant cleanup, scheduler races, authorization/prompt-injection tests, crash recovery, migrations and rollback, artifact integrity and security review. Mock tests must not require provider credentials. Live evals opt-in with explicit cost/privacy limits.

Proposed gates (not measured): all required CI green for release commit; no unresolved critical/high issues in release threat model; zero known mandatory sanitizer failures/races/deadlocks; 24 CPU-hours fuzz per critical parser before v1; at least 1,000 fault-injection trials without silent acknowledged task loss or unsafe replay; 72-hour soak without crashes/orphans/unbounded growth; 30-day controlled daily-use beta with incident tracking; verified restore/upgrade/rollback; SBOM, dependency review, signed artifacts/provenance; documented supported Linux/compiler matrix, threat model, runbooks, installation and recovery.

Proposed performance targets on documented reference host: idle RSS <=64 MiB (excluding workers/models), idle CPU <=1%, startup <=2s, local admission p95 <=100ms, mailbox p95 <=20ms, cancellation acknowledgment <=1s, worker termination <=5s after hard deadline, 100 concurrent logical mock agents subject to configured limits, 100k stress events, zero acknowledged loss in tested recovery scenarios, backup RPO <=24h and restore RTO <=30min. Calibrate and record exact methodology; do not call targets measurements.

Evaluation suites: coding correctness with immutable tests; security detection precision/recall with labeled logs and evidence; infrastructure diagnosis; reminders and notification delivery; research citation verification; hostile content; swarm success/cost; recovery. Track task success, latency, cost per success, tokens, tool errors, denied effects, human interventions and false positives/negatives. Compare same model, prompt, workload and budget; do not confuse LOC or agent count with quality.

Deploy dedicated unprivileged service account on always-on Linux host; private IPC/VPN, minimal egress, protected state, encrypted backups as appropriate, rotated secrets, updates and rollback, quotas and emergency stop. Keep investigation runtime/evidence separate from potentially compromised monitored servers. Prefer read-only scoped collectors/SIEM APIs over unrestricted SSH. Do not send raw secrets or sensitive telemetry to remote models without policy. Detection systems handle high-volume telemetry; agents investigate selected signals.

End-to-end release scenario: owner sends Telegram message requesting last 24h server log analysis; gateway authenticates and persists request; runtime selects single agent or bounded delegation; read-only collectors return evidence; agent reports uncertainty and references, no mutation; owner requests monitoring every 30 minutes until morning; scheduler persists jobs and sends scoped notifications after restart. Unauthorized senders, malicious logs, provider errors, missing telemetry and ambiguous delivery are tested. No claim of compromise without evidence.

## 11. Repository evolution and collaboration

Keep existing include/aegis, src/core, src/cli, src/providers, src/tools and CMake modules. Introduce daemon, scheduler, swarm, state, policy, executor/sandbox, gateway (IPC/HTTP/Telegram/webhook), context/memory/skills, observability and platform modules only as real implementations justify them. Add schemas, migrations, SDKs, tests by category, evals, benchmarks, packaging/systemd, ADRs and operations docs incrementally. No empty directory/stub explosion. Do not choose license without owner decision.

One bounded work package per Codex task/PR. ChatGPT assists with architecture, scoped task preparation and independent review; Codex implements and tests; owner approves scope and merge. All durable handoff information belongs in repository, not private chat memory. See root AGENTS.md and production-backlog.md. Report exact commands, results, skipped checks, remaining risks and commit SHA. Do not claim production readiness based on documentation.

## 12. Research references

These are design inspirations and primary documentation; they are not proof of Aegis implementation or qualification. Revalidate changing specifications before implementation.

- OpenAI Codex loop and app server: https://openai.com/index/unrolling-the-codex-agent-loop/ and https://openai.com/index/unlocking-the-codex-harness/
- Anthropic simple composable agents: https://www.anthropic.com/research/building-effective-agents
- Anthropic managed agent separation: https://www.anthropic.com/research/managed-agents
- Anthropic research system: https://www.anthropic.com/research/multi-agent-research-system
- Anthropic evals: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- Cursor long-running autonomous coding: https://cursor.com/blog/scaling-agents
- Google scaling study: https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/
- Hermes Agent: https://github.com/NousResearch/hermes-agent
- LangGraph: https://github.com/langchain-ai/langgraph
- Erlang/OTP: https://github.com/erlang/otp
- Ray: https://github.com/ray-project/ray
- gVisor: https://gvisor.dev/
- OWASP Agentic Applications: https://genai.owasp.org/top-10-for-agentic-applications-2026/
- Linux Landlock: https://docs.kernel.org/userspace-api/landlock.html
- SQLite WAL: https://www.sqlite.org/wal.html
- Telegram Bot API: https://core.telegram.org/bots/api
- MCP: https://modelcontextprotocol.io/specification/
- WhatsApp Business policy: https://business.whatsapp.com/policy

Build the agent you can trust before building the swarm you can scale.

## Collaboration refinement — skill-assisted delivery

The nine repository engineering skills under `.agents/skills/` are now part of the development process, not product features. Use [Codex collaboration protocol](codex-workflow.md) for per-task skill routing, independent review, scoped remediation and exact-revision evidence. The architecture, milestone order, release gates and HAR-04 runtime skills scope remain unchanged. Skill presence does not establish activation or efficacy; evaluate with [the controlled pilot protocol](agent-skill-evals.md) only with owner-approved resources. GitHub is the shared handoff; owner launches Codex tasks and authorizes merges.
