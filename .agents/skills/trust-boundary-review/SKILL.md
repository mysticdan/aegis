---
name: trust-boundary-review
description: "Review security-sensitive data and authority flow in Aegis config, model output, tool registry, MCP, network, context, state and gateways."
---

# Trust Boundary Review

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
1. Identify asset, principal, trusted policy source, attacker-controlled input, crossing and effect. Draw a short source-to-sink map. Read docs/threat-model.md, policy-model.md and production-plan.md; distinguish current soft controls from future OS isolation.
2. Trace src/cli/cli.c and src/core/config.c configuration precedence, mode presets and workspace settings; workspace data must not expand trusted authority. Trace src/core/agent.c action parsing and src/tools/tool_registry.c dispatch, including direct or alternate effect paths.
3. Treat model output, logs, repo files, messages, skills, memory, HTTP responses and MCP results as data without authority. Inspect schema validation, size bounds, provenance, context separation and secret handling. Prompt instructions and redaction heuristics are not enforcement.
4. Inspect src/core/runtime.c, state_sqlite.c, trace_jsonl.c and event recording for protected storage, permissions, raw payloads, redaction across sinks and failed audit writes. Inspect src/tools/http/http_common.c and src/tools/mcp for trusted registration, egress controls, DNS/redirect handling, TLS, private endpoints, subprocess paths and credentials. Verify actual transport revision rather than assuming MCP semantics.
5. Test representative allowed and denied operations using synthetic inputs, isolated local endpoints and mock providers. Include alternate ingress, config override, malformed action, hostile tool output, canary secrets and failed audit persistence where relevant. Never use real secrets or external targets.

## Output
List trust boundaries, enforcement points, negative/positive test evidence and residual assumptions. For each finding identify what authority crossed, which path enabled it and impact. No security certification claim. Use capability-verification for exact permission semantics and linux-sandbox-review for kernel enforcement only when needed.
