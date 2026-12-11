---
name: linux-sandbox-review
description: "Review Linux filesystem confinement, subprocess execution, sandbox setup, resource limits and process cleanup in Aegis."
---

# Linux Sandbox Review

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
- Read docs/sandbox-model.md and threat-model.md. Trace src/tools/tool_path.c, file/git/shell/ops tools, tool_process.c and MCP subprocess paths. Current realpath and soft POSIX controls are not a hostile-code sandbox. Establish actual threat model, kernel features, user privileges and backend; never infer enforcement from a config flag.
- Filesystem: review validation-to-use races, directory-FD ownership, descriptor-relative opens, openat2 resolution constraints, symlinks, hardlinks, mount crossings, magic links, special files, rename/write semantics and restrictive permissions. Inspect final opened object and every alternate path; no string-prefix security claim.
- Execution: inspect argv versus shell strings, indirect execution via build/test/Git, environment/FD inheritance, cwd, privilege drop and initialization order. For future isolation backends, verify no_new_privs, namespace/mount setup, Landlock ABI and handled rights, seccomp architecture and rules, cgroup admission and aggregate limits as applicable. No silent weaker fallback on missing features or failed setup.
- Supervision: verify monotonic deadlines cover stdin, output and waits; nonblocking/bounded I/O, EINTR/partial operations, cancellation, process groups or cgroup descendant cleanup, PID reuse, checked limits, wait/reap and failure propagation. Review unsafe post-fork work when threads exist.
- Use disposable workspaces and synthetic child programs to test allowed access, denied sibling/secret paths, symlink swap, special files, network denial against local test endpoints, excessive output, blocked stdin, timeout and descendant cleanup. Never modify host security or probe external targets; report unsupported features as BLOCKED.

## Output
Report enforcement matrix by filesystem/network/process/resource boundary, setup failures, actual negative/positive tests and surviving descendants. Separate soft restrictions from kernel guarantees and note shared host kernel risk. Reference Linux openat2, Landlock and cgroup docs; a successful self-check is not a proof of isolation.
