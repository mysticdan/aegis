---
name: complexity-reduction
description: "Simplify Aegis code, dependencies or architecture without weakening security, compatibility, observability or test coverage."
---

# Complexity Reduction

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Identify a concrete problem (duplicate implementation, unused abstraction, excessive coupling or measured overhead). Read actual callers and tests; map public interfaces, build targets and runtime contracts. Do not use LOC alone as success.
2. Propose the smallest change that removes duplication or simplifies ownership. Preserve shared registry/policy/execution paths, error handling, bounded resources, auditability and adapter independence. Keep C core and existing CMake targets unless the task explicitly authorizes changes.
3. Check whether apparently redundant code enforces different trust boundaries or handles a failure case. Preserve defensive validation and negative tests unless equivalent protection is demonstrated. Avoid combining unrelated refactors with security fixes.
4. Do not add empty modules, frameworks, speculative distributed machinery, dependencies or orchestration layers to make a design look mature. Future swarm primitives should be added only when their backlog milestone requires them.
5. Compare before/after behavior with focused regression and existing suite. For performance claims, measure comparable workloads and configurations; distinguish runtime overhead from model/network time. Report tradeoffs and rollback.

## Output
Explain concrete complexity removed, preserved invariants, affected interfaces, test evidence and residual tradeoffs. If simplification weakens a security or reliability property, reject it. Do not edit on an analysis-only request.
