# Claude Code hook (`oac hook`)

This page summarises what the `oac hook` handler does on `main`, and how the Claude Code `SessionStart` hook is
configured. The normative text is [`spec/bindings/mcp.md`](https://github.com/RossGraeber/OAC/blob/main/spec/bindings/mcp.md)
section 8.1 (requirements MCPB-CLD-004 to MCPB-CLD-010). Where this page and the spec differ, the spec wins.

## What the handler does

- Claude Code runs the hook with a JSON object on standard input. For a `SessionStart` input the handler parses it and
  sends it to the OAC server as one JSON line (MCPB-CLD-004, MCPB-CLD-005). It does not copy the raw bytes (MCPB-CLD-006).
- It writes nothing to standard output (MCPB-CLD-007). Claude Code adds a `SessionStart` hook's standard output to
  Claude's context, so any byte there would reach the model.
- It exits 0 whatever happens and says why on standard error, in words that hold none of the input
  (`cli/src/hook.rs`, `cli/src/verbs.rs`).
- It reads no environment variable and holds no key. Key material lives in the daemon only.
- It is registered for `SessionStart` only (MCPB-CLD-008). The server ignores other events as native signals
  (MCPB-CLD-009) and never ends an attachment because of them (MCPB-CLD-010).

## Current limit

The `oac` binary on `main` cannot reach a daemon. Its connector is a stub (`cli/src/main.rs`) until the daemon slice
merges (PR #413, open). Today a hook input is dropped with a diagnostic, and the session stays unbound. That is the
fail-closed behaviour: nothing is bound, and nothing is delivered.

## How the hook is configured

- Spec section 8.1 fixes what the handler may do. It does not give a settings snippet.
- The launch script that registers the handler for `SessionStart` is the G11 deliverable (`cli/src/hook.rs` module
  documentation). It is not merged. Until it is, the hook is not a supported configuration, and this page gives no
  settings file to copy.
- Evidence: Claude Code `2.1.285` wrote a `SessionStart` input as one line when captured on 2026-10-12. The first-party
  hooks reference does not say that the input is one line, so it is recorded as an observation (spec section 8.1).
