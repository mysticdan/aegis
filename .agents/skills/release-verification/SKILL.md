---
name: release-verification
description: "Verify Aegis CI, acceptance criteria, packaging or release readiness against the exact candidate revision."
---

# Release Verification

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Identify task ID and exact base/head/release SHA, scope and applicable gates from docs/production-backlog.md and production-plan.md. A historical green run or a plan is not current evidence.
2. Inspect CMakeLists.txt, cmake modules and actual workflow when present. Confirm supported C23 GCC/Clang, BUILD_TESTING=ON, AEGIS_BUILD_APP=ON for CLI coverage, normal and sanitizer configurations, all expected test registrations and failure propagation. Use ctest --test-dir BUILD_DIR --output-on-failure --no-tests=error on supported CTest; check test counts and instrumentation of libraries and test executables.
3. Verify actual logs, exit codes, run SHA, required jobs and runner/compiler versions; no secrets/live provider calls by default. Distinguish skipped, pending, blocked and failed checks. Never treat a missing workflow as success.
4. For release qualification, verify security findings, sanitizer/fuzz/stress/soak evidence, backup/restore, upgrades, supported host matrix, dependency provenance/SBOM/signatures and operational runbooks as required by milestone. Benchmark targets are not results; record methodology, samples and uncertainty. A changed candidate needs fresh applicable evidence.
5. Report GO only for the stated scope when every mandatory gate is evidenced. Do not merge, tag, select a license, publish or deploy without explicit owner authorization.

## Output
Gate ledger: PASS/FAIL/BLOCKED/NOT RUN/PENDING, exact evidence link or command, revision and owner of unresolved items. State scoped GO/NO-GO and why. Review-only tasks do not modify source. Self-review is not independent review.
