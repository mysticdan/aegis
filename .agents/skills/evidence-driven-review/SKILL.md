---
name: evidence-driven-review
description: "Review Aegis code or a PR for reachable correctness and security defects; verify invariants, callers and regression evidence."
---

# Evidence Driven Review

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Pin the reviewed SHA and diff base. Read AGENTS.md and relevant production backlog, threat model and subsystem contracts; documentation is intended behavior, not evidence that it is enforced.
2. Map changed functions, callers, error paths and trust boundaries. Start at actual ingress, follow normalized actions through src/core/agent.c and src/tools/tool_registry.c where relevant, then trace effects and persistence. Identify affected unchanged callers and configurations.
3. For each candidate, state the invariant, required attacker/environment conditions, reachable path and impact. Inspect all upstream and downstream guards, ownership, synchronization and error handling; actively try to disprove the candidate.
4. Reproduce with a minimal disposable fixture when safe and available. Distinguish static proof, reproduced failure and unverified suspicion. Inspect test assertions and negative controls rather than test names. For a confirmed root cause, check relevant sibling paths for variants without broadening implementation scope.
5. Track inspected files/functions and untested paths; a sampled review is not a comprehensive audit. Review only unless explicitly asked to patch.

## Output
Report actionable findings by severity and confidence, with file:line, violated contract, trigger, impact, evidence and minimal remediation. Separate residual concerns and missing prerequisites. Report revision, scope and commands/results. If no actionable finding is established, state that within the reviewed scope, not that the code is secure. Select a domain skill only when the boundary warrants it.
