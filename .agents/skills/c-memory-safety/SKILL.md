---
name: c-memory-safety
description: "Review or implement C changes involving allocation, object lifetime, buffer lengths, parsing, ownership, cleanup or undefined behavior."
---

# C Memory Safety

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
- Read public ownership contracts in include/aegis and actual implementations. Start with affected src/core/action.c, context.c, agent.c, src/providers/http_json.c, src/utils/str.c, tool results or state code as applicable. Draw an ownership ledger: allocation API, owner, borrowed aliases, transfer, lifetime, destructor.
- Check every success, early-return, partial-init and failure branch. Match allocator families (including cJSON allocator APIs); distinguish borrowed SQLite text from owned copies and finalize statements only after use. Do not assume a cleanup call succeeds or an object is initialized. Check repeated clear/free and use after realloc.
- Trace lengths from untrusted input through integer conversions and allocation/copy arithmetic. Check addition and multiplication overflow, signed/unsigned conversions, NUL space, embedded NUL, truncation, array bounds, maximum depth and size, printf formats and string termination. Check cJSON types and duplicate/unknown keys at the relevant boundary.
- Verify error propagation and ownership after failed allocations and API calls. Examine FD, FILE, curl and SQLite handle release alongside heap cleanup. If concurrency is introduced, inspect shared ownership, callback lifetime and destruction ordering; ASan is not a race detector.
- Run existing CTest suites with supported GCC/Clang and separate ASan/UBSan configuration per AGENTS.md. Use LSan where supported; record compiler/runtime limitations. Use targeted malformed, boundary and allocation-failure fixtures as feasible. Do not hide reports with suppressions or disable instrumentation.

## Output
Provide ownership ledger for changed contracts, confirmed findings with reachable paths, tested limits and cleanup outcomes. A clean sanitizer run covers only exercised paths; it does not prove memory safety. See SEI CERT C MEM/INT/ERR rules and Clang sanitizer documentation linked in docs/agent-skills.md.
