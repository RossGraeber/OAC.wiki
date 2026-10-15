# Current status

This page summarises [the status ledger](https://github.com/RossGraeber/OAC/blob/main/docs/planning/STATUS.md),
which is the authoritative record. It was last checked against `main` at `ff63f4f` (2026-10-15; PR #408 and PR #413
merged). It is an overview and not normative: the specification in `spec/` in the repository is.

## Stage and gate verdicts

- **Stage 4 (adapters and the Zenoh transport) is open**, since 2026-10-08 (#6). The Stage 3 exit is recorded in
  `docs/planning/decisions/F-6-stage3-exit.md`.
- Gate verdicts (`docs/planning/STATUS.md`, "Gate verdicts"): G1 PASS, G2 PASS, G3 PASS, G4 PASS, G5 PASS. G5's Codex leg
  failed in its first spike (2026-09-27) and passed a re-run under a revised framing (2026-10-02, C13).
- Harness versions float and only warn; they never gate a verdict (#216). Pinned external surfaces are listed in
  [`docs/planning/PINS.md`](https://github.com/RossGraeber/OAC/blob/main/docs/planning/PINS.md).

## What is on `main`

- **`oac start`** (PR #413): runs the per-device daemon in the foreground, or with `--detach` in the background. A second
  start reports that a daemon is already running. It refuses to run while the test-isolation variable `OAC_SCOPE` is set.
- **`oac mcp-shim --harness <claude|codex>`** (PR #413): the stdio server a harness starts. It relays bytes to that
  harness's endpoint on the daemon. With no daemon running, it says to run `oac start`.
- **`oac hook`** (PR #405, connected to the daemon by PR #413): the Claude Code `SessionStart` hook handler. See
  [Claude Code hook](Claude-Code-Hook).
- **Device key store** (PRs #315 and #407): the operating system's credential store, or an encrypted file where none exists.
- **Peer observation** (PR #410): which harness process a local connection belongs to, read from the operating system
  (Windows and Linux; macOS is written but not built).
- **Local IPC** (PR #411): a per-user named pipe on Windows or a per-user socket on Unix, with operating-system peer
  authentication and a one-daemon lock.
- **Core library** (`core/`, crate `oac-core`): envelope, signing, replay, pairing, presence, receipt and sealing logic,
  with tests in `core/tests`.
- **Adapter and transport code**: the Claude adapter (`adapters/claude`), the Codex adapter (`adapters/codex`), and the
  Zenoh transport (`transports/zenoh`), with contract and conformance tests.
- **Interfaces 0.9** (PR #408): IFC-TRN-118 and IFC-TRN-119 (declared payload size and reliability), IFC-TRN-120 to
  IFC-TRN-125 (carrier appearance and the core's announcements). Interfaces 0.9, security 0.5 and session-channels 0.3 are in force (PRs #408 and #418).

The daemon test (`cli/tests/daemon.rs`) runs the daemon, the shim and the hook as real processes on Windows. The live
run is different: a Claude Code session started through `oac`, and `oac start` on a real device key, are operator steps.

## Not on `main` yet, or not run

- **Known issue (fix pending):** `oac start` panics when it starts the real Zenoh transport, with "Zenoh runtime doesn't
  support Tokio's current thread scheduler" (reported from G9 Leg C; not reproduced in this sweep). The fix is a
  multi-thread runtime with one worker, pending the lead's approval of Tokio's `rt-multi-thread` feature. Until it merges, `oac start`, in the foreground and with `--detach`, is not usable at all.
- **`oac status`, `oac sessions`, `oac doctor` and `oac stop`** (G10). A detached daemon writes no log (its stderr is discarded) on every platform; on Windows it also has no clean shutdown and can only be killed. `oac stop` is G10.
- **Residuals in the daemon's code:** the hook connection lingers at most 3 seconds; the outbound relay bound is per
  stall, not hard (tracked in #414).
- **The live legs:** operator runs; the live Claude Code leg has not run. The daemon test (`cli/tests/daemon.rs`) runs on Windows and Linux.
- **The Codex endpoint:** there is no Codex adapter until G7 and G8.

Do not read this page as a released product. There is no release yet.
