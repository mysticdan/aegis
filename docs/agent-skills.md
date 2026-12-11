# Aegis engineering skills

These repository-scoped, instruction-only skills assist Codex and other compatible coding agents in developing and reviewing Aegis. They are not Aegis runtime skills, plugins, MCP servers, security enforcement or authorization grants. The runtime skill subsystem remains HAR-04. Root AGENTS.md and user-authorized scope govern work.

## Selection

See [Codex collaboration protocol](codex-workflow.md) for full backlog routing, short task prompts, task sizing and evidence handoff. The table below is a quick reference for the initial engineering/security phase.

Use one primary skill and at most one relevant companion by default; additional skills require a concrete reason. Do not preload every body. Explicitly select the named skill or ask the agent to read .agents/skills/<name>/SKILL.md if discovery is unavailable. Codex documents repo-local discovery under .agents/skills; confirm actual activation in the Cloud/client environment, not just file presence. Check the current branch and avoid ambiguous same-name global skills.

| Work | Primary | Optional companion |
| --- | --- | --- |
| BASE-01, BASE-02, REL-01/02/03 | release-verification | root-cause-investigation for failures |
| PR or code audit | evidence-driven-review | relevant domain |
| Build/test regression | root-cause-investigation | c-memory-safety for memory defects |
| C ownership, parsing and cleanup | c-memory-safety | fault-injection |
| SEC-01, SEC-07, SEC-08 | trust-boundary-review | capability-verification or linux-sandbox-review |
| SEC-02, SEC-04, SEC-05 | linux-sandbox-review | fault-injection |
| SEC-03, SEC-06 | capability-verification | trust-boundary-review |
| SEC-09, crash and reliability tests | fault-injection | evidence-driven-review |
| Simplification | complexity-reduction | evidence-driven-review |

Examples: "Implement BASE-01 using release-verification; use root-cause-investigation only for actual failures." "Review SEC-02 using linux-sandbox-review; no edits." Skills do not authorize later backlog work, host configuration changes, publication or live tests.

## Research and design decisions

Reviewed 2026-12-12 against Aegis master at 1e752823c7d4a4d84bed2b8e378b65942cd575ff. The pack is original, tailored instruction text, not vendored third-party code or copied skill bundles. Dokslifernia's repo-local review/evaluation approach informed the layout; Aegis-specific procedures reflect current C source paths and planned security contracts. References are documentation, not executable dependencies.

- [Agent Skills specification](https://agentskills.io/specification) and [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills): matching folder/name, short YAML discovery metadata and on-demand instructions. No allowed-tools preapproval, hooks or executable resources.
- [OpenAI skill evals](https://developers.openai.com/blog/eval-skills), [skill design](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), [OSS maintenance](https://developers.openai.com/blog/skills-agents-sdk): explicit and implicit activation, observable acceptance, avoid context bloat.
- [SkillsBench](https://www.skillsbench.ai/): curated skill effects vary by task/model; do not transfer aggregate benchmark results to Aegis. Measure locally.
- [Trail of Bits skills](https://github.com/trailofbits/skills): trace call paths and invariants, challenge findings, review sibling variants; no external scripts, subagent orchestrators or scanning plugins imported.
- [Superpowers systematic debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) and [verification](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion): reproduce before patching, require fresh evidence, not unconditional workflows.
- [SEI CERT C rules](https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/): allocation/ownership, integer arithmetic, return codes and failure paths. [Clang ASan](https://clang.llvm.org/docs/AddressSanitizer.html), [TSan](https://clang.llvm.org/docs/ThreadSanitizer.html), [libFuzzer](https://llvm.org/docs/LibFuzzer.html): instrumentation and bounded test evidence, not guarantees.
- [Linux openat2](https://man7.org/linux/man-pages/man2/openat2.2.html), [Landlock](https://docs.kernel.org/userspace-api/landlock.html), [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html): separate path resolution, access control and resource enforcement; check actual supported kernel features.
- [SQLite atomic commit](https://sqlite.org/atomiccommit.html) and [WAL](https://sqlite.org/wal.html): transactional state and recovery assumptions; external effects are not automatically atomic with DB writes.
- [OWASP Agentic Top 10](https://genai.owasp.org/top-10-for-agentic-applications-2026/) and [MCP security guidance](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices): untrusted model/content/tool input, delegation, confused deputy, SSRF and tool boundaries. Not a certification; recheck protocol revision.

## Scope and evolution

Nine initial skills cover the current native harness and security foundation. No extra dependency or runtime changes. Current CTest targets include tool, context, runtime, CLI and tool-catalog sync tests; verify registration on the actual revision. Existing sandbox is soft POSIX, and daemon, durable workflow, swarm, and runtime skill loader are planned, not verified features.

Add dedicated concurrency/scheduler/durable-execution, protocol, context and swarm evaluation skills only when corresponding backlog work and concrete failure patterns warrant them. Consolidate overlapping instructions. Review any external addition for license, provenance, pinned revision and executable content before enabling; keep untrusted repository changes from expanding tool permissions.

See [agent-skill-evals.md](agent-skill-evals.md) for the proposed evaluation design. No model evaluation trials have been run as part of this documentation commit.
