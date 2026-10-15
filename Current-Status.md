# Current status

This page summarises [the status ledger](https://github.com/RossGraeber/OAC/blob/main/docs/planning/STATUS.md),
which is the authoritative record. It was last checked against `main` on 2026-10-15 (`d4dd31b`, PR #411 merged).
It is an overview and not normative: the specification in `spec/` in the repository is.

## Stage and gate verdicts

- **Stage 4 (adapters and the Zenoh transport) is open**, since 2026-10-08 (#6). The Stage 3 exit is recorded in
  `docs/planning/decisions/F-6-stage3-exit.md`.
- Gate verdicts (`docs/planning/STATUS.md`, "Gate verdicts"): G1 PASS, G2 PASS, G3 PASS, G4 PASS, G5 PASS. G5's Codex leg
  failed in its first spike (2026-09-27) and passed a re-run under a revised framing (2026-10-02, C13).
- Harness versions float and only warn; they never gate a verdict (#216). Pinned external surfaces are listed in
  [`docs/planning/PINS.md`](https://github.com/RossGraeber/OAC/blob/main/docs/planning/PINS.md).

## What is on `main`

- **`oac hook`** (PR #405): the Claude Code `SessionStart` hook handler. See [Claude Code hook](Claude-Code-Hook).
- **Device key store** (PR #407): the operating system's credential store, or an encrypted file where none exists.
- **Peer observation** (PR #410): which harness process a local connection belongs to, read from the operating system
  (Windows and Linux; macOS is written but not built).
- **Local IPC** (PR #411): a per-user named pipe on Windows or a per-user socket on Unix, with operating-system peer
  authentication and a one-daemon lock.
- **Core library** (`core/`, crate `oac-core`): envelope, signing, replay, pairing, presence, receipt and sealing logic,
  with tests in `core/tests`.
- **Adapter and transport code**: the Claude adapter (`adapters/claude`), the Codex adapter (`adapters/codex`), and the
  Zenoh transport (`transports/zenoh`), with contract and conformance tests. Their live end-to-end flow has not been run
  on `main`.

## Not on `main` yet

- The **daemon**, `oac start` and `oac mcp-shim` (PR #413, open). Until it merges, the `oac` binary has no connection to a
  daemon, so no message is delivered end to end by the binary. These commands will be documented after #413 merges.
- **Interfaces 0.9** (PR #408, open).

Do not read this page as a released product. There is no release yet.
