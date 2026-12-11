---
name: fault-injection
description: "Design and execute bounded Aegis failure tests for OOM, disk-full, partial I/O, provider errors, process death and recovery."
---

# Fault Injection

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Pin baseline, choose a specific invariant and enumerate failure points at allocation, open/read/write, SQLite prepare/bind/step/finalize/commit, process creation/wait, provider response and event persistence. Use existing tests/test_tools.c, test_runtime.c, test_context.c and test_cli.py where applicable.
2. Define a deterministic trigger and expected observable outcome before testing. Prefer narrow test seams or controlled fakes, temporary directories, bounded subprocesses and mock providers. Do not introduce global production fault toggles or fill the host disk. Use a safe bounded fixture for ENOSPC; distinguish synthetic error injection from genuine OS fault.
3. Assert error propagation, memory/FD/child cleanup, protected state consistency and absence of unauthorized effects. Check both failed and successful control paths. For future durable runs, interrupt before intent, after intent, during effect and before/after outcome; ambiguous external effects must not be blindly repeated. Test recovery from real persisted state, not just a mock status.
4. Bound attempts/time and record seed, trigger, environment and exact commands. Separate ASan/UBSan from TSan builds if concurrency exists. For parser fuzz work, use bounded input, deterministic harnesses, sanitizer instrumentation, minimal corpus, reproducible crash artifacts and regression tests; do not confuse coverage with correctness.
5. Inspect all relevant outcomes and logs; no flaky test masking or silently weakened assertions. If required OS support or test seam is missing, report the limitation and propose scoped follow-up.

## Output
Fault matrix: injection point, actual/simulated fault, invariant, expected and observed outcomes, cleanup and test evidence. Label not run and blocked cases; do not claim future checkpoint/recovery mechanisms already exist.
