# Security

This page summarises OAC's security model. The normative text is in the repository:
[`spec/security.md`](https://github.com/RossGraeber/OAC/blob/main/spec/security.md) (the wire-level model) and the
[security plan](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/06-security.md) (the threat table and
the accepted residuals). The [status ledger](https://github.com/RossGraeber/OAC/blob/main/docs/planning/STATUS.md)
records what is verified. Where this page and the repository differ, the repository wins.

**Authenticated peer messages remain untrusted content and may contain prompt injection.** Authentication identifies the
sender. Authorization permits delivery. Neither authorizes the receiving harness to obey the body.
See [security plan section 2](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/06-security.md).

## Identity and keys

```text
Security principal -> Device -> Harness -> Session
```

Each device has one Ed25519 keypair. Session registration derives its authority from that device key; sessions do not
hold separate signing keys. The daemon binds opaque OAC IDs to harness-native sessions. Aliases and identity claims in
message text do not establish authority.

The device key store (`cli/src/keystore.rs`, PRs #315 and #407) keeps the key in the operating system's credential store, or
in an `age`-encrypted file where no credential service exists. Provider login remains each harness's responsibility. OAC does
not reuse another harness's provider credentials. See the
[identity decision](https://github.com/RossGraeber/OAC/blob/main/docs/planning/decisions/C4-session-identity.md).

## Trust boundaries

| Boundary | Check | Limit | State on `main` |
|---|---|---|---|
| Shim to local daemon | Windows named-pipe DACL or Unix socket modes, and OS peer credentials | Same-user process identity alone does not prove a claimed harness or session | Local IPC (PR #411) and the daemon test on Windows (PR #413). A test with a second real account has not run |
| Device to device transport | Encryption and coarse transport access control | Transport identity does not authenticate message content | Zenoh transport code and tests merged. The live two-host plan is not complete (`tests/integration/README.md`) |
| Envelope to daemon | Signature, freshness, duplicate suppression, and session authorization | Successful verification grants delivery, not permission to obey | Core logic and tests merged (`core/`) |
| Adapter to harness | Machine-set provenance kept separate from untrusted text | Rendering alone does not eliminate prompt injection | G5 passed for both providers, on the gate client. The adapters are not yet run end to end on a live harness |

Transport-specific identifiers are not OAC security principals. See
[security plan sections 3 and 6](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/06-security.md).

## Pairing and authorization

Same-user local integrations rely on authenticated local IPC. A connection is paired with a harness session by what the
operating system reports about its process ancestry: the nearest `claude` or `codex` ancestor, with its start time and
working directory (`cli/src/peer/`). LAN pairing establishes trust between device keys through an operator-confirmed code.
**Pairing does not grant blanket access to every session on a device.**

Discovery and delivery start denied. Explicit sender allowlists address particular OAC session IDs and are scoped by the
registered `working_directory`. A new session gets a new ID and inherits no prior grant. Deregistration makes old grants
inert; revoking pairing removes the grants it seeded.

## Accepted residuals of local IPC and peer pairing

**Accepted by the lead on 2026-10-15** for v0.1. They are stated in the security plan (section 12 and threat rows 13 and 24)
and in `docs/planning/v0.1/11-risks.md` (`RISK-LOCAL-IPC`).

1. **Same-key denial of service by any same-user process (Windows).** Any same-user process can share Claude's pairing key,
   for example as a child created with the real `claude.exe` as its parent, not only as one of Claude's descendants. The
   effect is availability only: the victim's attachment is withheld, and nothing binds to the other process.
2. **Name matching authenticates nothing against same-user code.** A same-user program named `claude` (or `codex`) becomes
   a harness with its own key and working directory. It gains nothing beyond what the user's own processes already hold.
3. **The peer process id is read at accept.** Under daemon load a reused id is mis-attributed to another same-user process
   rather than refused.

All three sit inside one OS user. A second real account has not been tested (`RISK-LOCAL-IPC` residual 1 and risk row 20).

## Daemon residuals (PR #413)

- The hook's connection lingers at most 3 seconds, so the daemon can look up the peer after accepting it.
- The outbound relay's backpressure bound is per stall, not hard. A hard bound needs a credit or bounded writer in the core,
  tracked in #414.
- `OAC_SCOPE` is a test-isolation namespace that changes no check. `oac start` refuses it, because the device key is the
  user's one in every namespace.
- A detached daemon (`oac start --detach`) writes no log (its stderr is discarded) on every platform; on Windows it has no clean shutdown and can only be killed. `oac stop` is G10.

## Tampering, freshness, and replay

Device signatures bind the signed envelope fields. The design independently checks receiver-clock freshness and any
sender-declared TTL, then suppresses repeated signed key and nonce pairs using a bounded in-memory cache.

A daemon restart empties the cache, so messages still within the freshness window can be replayed during that gap.
Duplicate suppression is not exactly-once delivery, and the cache is not a durable offline mailbox. See the
[envelope-auth decision](https://github.com/RossGraeber/OAC/blob/main/docs/planning/decisions/C5-envelope-auth.md).

## Provenance and permissions

Machine-set sender provenance must stay separate from message text, which may falsely claim to be an operator, another
peer, or a system instruction. The receiving harness keeps its own policy and tool-permission decisions.

Delivery authorization does not grant tool approval or control of an active turn. Permission relay is off by default in
the v0.1 plan; enabling it requires a separate, explicit decision.

## Current evidence and remaining risks

- G5 (provenance) passed on both providers. Claude passed at the 2026-09-27 spike. Codex failed that spike, then passed a
  re-run on 2026-10-02 under the revised framing (C13). That run tests the reconstructed gate client, not OAC's own adapter.
- The daemon test (`cli/tests/daemon.rs`, PR #413) runs the daemon, the shim and the hook as real processes on Windows, with
  two same-user sessions bound by their observed harness process. It does not test a spoofed `CLAUDE_CODE_SESSION_ID`, and
  the live Claude Code leg has not run.
- Payload sealing, the per-recipient encryption, is specified in `spec/security.md` section 14 (ADR-001-A4). Full
  end-to-end encryption beyond it is deferred.
- Remaining risks: replay across a daemon restart; the same-user residuals above; the hook-to-shim pairing, whose binding
  runs in the daemon test on Windows and Linux but whose live Claude Code leg has not run.

The full threat inventory covers impersonation, unauthorized discovery and routing, tampering, replay, prompt injection,
compromised transport, cross-project disclosure, and credential leakage. Mitigations need passing proving tests. See
[security plan section 14](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/06-security.md),
[risks](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/11-risks.md), and
[gate evidence](https://github.com/RossGraeber/OAC/blob/main/docs/planning/gates/README.md).
