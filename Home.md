# Open Agent Channels

![OAC — Open Agent Channels](https://raw.githubusercontent.com/wiki/RossGraeber/OAC/oac-test-card.svg)

**Messages between live AI harness sessions.**

OAC is a provider-neutral messaging project for existing AI harnesses. Its intended operation is direct, active delivery
and replies between sessions launched OAC-enabled. OAC is not an agent framework: each harness keeps its own inference,
provider credentials, context and policy.

**Project phase:** pre-release, in build. Stage 4 (adapters and the Zenoh transport) is open. The
[status ledger](https://github.com/RossGraeber/OAC/blob/main/docs/planning/STATUS.md) is authoritative for stages, gate
verdicts, and open findings. The repository is the source of truth; this wiki is an overview and is not normative.

## Find your way

| Page | Purpose |
|---|---|
| [🧭 Getting started](Getting-Started) | Explore the repository and make a first contribution |
| [📍 Current status](Current-Status) | What is merged, what runs on `main`, and what is not built yet |
| [🔨 Build and test](Build-and-Test) | The toolchain, the `oac` binary, and the default local check |
| [🪝 Claude Code hook](Claude-Code-Hook) | What `oac hook` does and how its SessionStart hook is configured |
| [🏗️ Architecture](Architecture) | Messaging layers and project boundaries |
| [📨 Communication](Communication) | Message flow, addressing, replies, and delivery semantics |
| [🔐 Security](Security) | Identity, authorization, trust boundaries, accepted residuals, and remaining risks |
| [🛠️ Tooling & credits](Tooling-and-Credits) | Third-party projects, including herdr |
| [📺 Brand assets](https://github.com/RossGraeber/OAC/blob/main/docs/assets/README.md) | SVG, plain text, and ANSI character-art logo |
| [🧪 Gate evidence](https://github.com/RossGraeber/OAC/blob/main/docs/planning/gates/README.md) | Recorded validation experiments |

[Repository](https://github.com/RossGraeber/OAC) · [Issues](https://github.com/RossGraeber/OAC/issues) ·
[Planning package](https://github.com/RossGraeber/OAC/tree/main/docs/planning/v0.1)
