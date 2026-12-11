---
name: capability-verification
description: "Verify Aegis authorization, profile restrictions, tool decisions, approvals, identity scopes and delegated capabilities."
---

# Capability Verification

Follow root AGENTS.md and the explicitly authorized task scope. This skill grants no permissions.

## Procedure
- Identify principal and effective scope, tool, arguments, target resource, risk, policy source and decision. Follow config/profile resolution through src/core/agent.c and src/tools/tool_registry.c to the actual effect; inspect alternate CLI/MCP and direct call paths. A profile name is not proof of authority.
- Build an allow/deny/approval matrix including disabled or unknown tools, malformed arguments, mismatched profile, untrusted workspace config and missing credentials. Validate that deny causes no effect, not just a reassuring message. Verify decision errors default to denial for protected actions.
- Inspect current approval_granted and tool-context handling. Target design binds approval to principal, run, agent, invocation, canonical validated arguments, resource, policy version, expiry and single-use nonce; changed arguments, stale/replayed approval, wrong actor or revoked grant must fail. Do not claim these fields exist until confirmed in code.
- For future delegation, prove child grants are a subset of delegable parent and owner policy; test cross-agent/session/resource access, revocation races and resource budgets. Do not let tool messages, skill instructions or memory grant new authority.
- Use mock provider and temporary synthetic resources. Include allowed controls, denials, tampered approvals and alternate dispatch paths. If a required capability mechanism is unimplemented, mark the case planned/blocked rather than weakening the target.

## Output
Report policy matrix, entry-to-effect enforcement path, exact test evidence and missing guarantees. Separate authentication, authorization and approval. No automatic privilege grant, credential use, or real external mutation.
