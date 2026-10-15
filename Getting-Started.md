# Getting started

OAC is pre-release, with Stage 4 open. There is no released OAC CLI to install. The `oac` binary built from `main`
has one verb so far, `oac hook`; see [Current status](Current-Status). Commands in the planning documents describe the
intended interface.

## Explore locally

```sh
git clone https://github.com/RossGraeber/OAC.git
cd OAC
```

Read these in order:

1. [README](https://github.com/RossGraeber/OAC/blob/main/README.md) for the project overview.
2. [Status](https://github.com/RossGraeber/OAC/blob/main/docs/planning/STATUS.md) for the current stage and open findings.
3. [ADR-001](https://github.com/RossGraeber/OAC/blob/main/docs/planning/ADR-001.md) and its [amendments](https://github.com/RossGraeber/OAC/blob/main/docs/planning/ADR-001-AMENDMENTS.md) for scope and boundaries.
4. [Design](https://github.com/RossGraeber/OAC/blob/main/docs/planning/DESIGN.md) and [gate evidence](https://github.com/RossGraeber/OAC/blob/main/docs/planning/gates/README.md) for the architecture and the observed results.

## Contribute

Choose an [issue](https://github.com/RossGraeber/OAC/issues) that belongs to an open stage.
Follow its **Skills:** line and [AGENTS.md](https://github.com/RossGraeber/OAC/blob/main/AGENTS.md).
The local skills are the maintained instructions for the work.

Build, then run the default check on Windows and in WSL, as described in [Build and test](Build-and-Test):

```sh
cargo build -p oac-cli
node scripts/local-ci.mjs
```

## Development tooling

[herdr](https://github.com/herdrdev/herdr) is used for scripted development and test runs. Read the
[OAC driver guide](https://github.com/RossGraeber/OAC/blob/main/tools/herdr/README.md) before running live scenarios:
those need external tooling and logged-in harnesses. See [Tooling & credits](Tooling-and-Credits) for roles and license records.
