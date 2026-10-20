# Build and test

These are the repository's own commands, as of `main` on 2026-10-20 (G10 verbs merged). OAC has no release package yet.

## Toolchain and binary

- `rust-toolchain.toml` pins Rust `1.98.1`. Rustup selects it automatically.
- `cargo build -p oac-cli` builds the `oac` binary (crate `oac-cli`, `cli/Cargo.toml`), at `target/debug/oac` (`oac.exe` on Windows).

## Run the daemon locally (operator step)

```sh
oac start                          # the daemon, in the foreground; Ctrl-C stops it
oac start --detach                 # in the background; returns once it serves (best effort on Windows)
oac status [--json]                # running? pid, version, uptime, device id, transport and adapter health
oac sessions [--json]              # this device's own sessions
oac doctor [--json]                # preflight checks; exit 1 only if one FAILs
oac stop [--json]                  # clean stop over the control endpoint (about 15 s; never kills)
oac mcp-shim --harness claude      # a harness starts this; do not type it by hand
```

Exit codes of `stop`, `status`, `sessions` and `doctor`: `0` ok (`stop` also when no daemon ran), `1` failed or timed out, `2` usage, `3` the daemon is not running (`status`, `sessions`), `4` unreachable or incompatible (another user's endpoint, busy, another control-protocol version). `--json` prints one object with `"oac_cli":1` on standard output; diagnostics go to standard error. Details: section 5 of [CLI and deployment](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/08-cli-and-deployment.md).

`oac start` takes the device key from your operating-system credential store, or from the encrypted file where no
credential service exists. Running it on a real device is an operator step, not part of the automated checks. `oac start`
refuses to run while `OAC_SCOPE` is set; that variable is for tests only. The daemon's log lines go to standard error and to a file that survives a crash (it is private to your user and rotated at 1 MiB; `oac start --help` prints its path). `oac stop` is the clean way to end a detached daemon.

Since PR #425 `oac start` serves on a multi-thread Tokio runtime (the reference transport refuses a current-thread one), so it works on the real Zenoh transport, in the foreground and with `--detach`.

## The default check

There is no GitHub-hosted CI. The checks run on your machine:

```sh
node scripts/local-ci.mjs            # the default tier
node scripts/local-ci.mjs --list     # print the steps, run nothing
node scripts/local-ci.mjs --only fmt,containment   # run some steps
```

Run the default tier on Windows and in WSL. Paste each summary into the pull request; it names the git HEAD SHA.
The contributor rules are in [AGENTS.md](https://github.com/RossGraeber/OAC/blob/main/AGENTS.md).

## Opt-in tiers

Run on demand: `node scripts/local-ci.mjs --tier keystore|scale|mutation|lan|g3-macos`. The `keystore` tier uses the real
operating-system credential stores; `g3-macos` runs only on macOS. The tiers are described in
[the test strategy](https://github.com/RossGraeber/OAC/blob/main/docs/planning/v0.1/09-test-strategy.md) section 3.

## Repository checks you can run alone

```sh
node scripts/check-skills.mjs
node scripts/check-herdr-containment.mjs
node scripts/check-fixture-manifest.mjs
node tools/herdr/run.mjs --self-test    # the herdr driver's self-test, test tooling only
```

herdr is development and test tooling. It is not an OAC runtime dependency. See [Tooling and credits](Tooling-and-Credits).
