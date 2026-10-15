# Build and test

These are the repository's own commands, as of `main` on 2026-10-15. OAC has no release package yet.

## Toolchain and binary

- `rust-toolchain.toml` pins Rust `1.98.1`. Rustup selects it automatically.
- `cargo build -p oac-cli` builds the `oac` binary (crate `oac-cli`, `cli/Cargo.toml`).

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
