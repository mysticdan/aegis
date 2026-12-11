---
name: root-cause-investigation
description: "Diagnose failing builds, CI, tests, crashes or regressions in Aegis before proposing a fix."
---

# Root Cause Investigation

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Capture exact revision, compiler/library versions, configuration, command, exit status and first meaningful error. Compare CI job logs and actual checkout SHA, not just badge status. Reproduce in a clean build or minimal fixture; note nondeterminism.
2. Identify the failing contract and trace backward from the observed failure to the first invalid state or assumption. Separate symptoms from root cause; compare working and failing paths. For sanitizer reports, inspect allocation, free and access stacks and symbolization.
3. Write a falsifiable hypothesis and choose one discriminating experiment. Avoid speculative edits and broad refactors. Check whether the failure is caused by implementation, fixture, unsupported environment or build setup.
4. When implementation is authorized, add a regression that fails for the intended reason before the fix where feasible. Make the smallest justified correction. Run the focused test and affected suite in clean configurations; verify no unrelated tests or hardening were disabled.
5. If repeated fixes fail, stop patch churn and reassess the hypothesis and ownership/contract. If environment prevents reproduction, record BLOCKED or not run; never simulate a passing test.

## Output
Report observed symptom, reproduction, hypothesis and disconfirming evidence, root cause (or remaining uncertainty), exact fix, before/after evidence and remaining risks. Do not silently turn a review into implementation.
