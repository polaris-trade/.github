# Polaris Trade

> **"Polaris Trade" is a working name.** It is a placeholder until a permanent brand is picked. Repos, tags, and docs may be renamed once that lands.

Umbrella for a set of low-latency Rust networking crates aimed at market-data ingestion and trading protocols. Organised as many small independent repos rather than one monolith so that:

- Each layer publishes on its own cadence.
- Open-source and proprietary modules stay physically separated.
- Downstream users depend only on the parts they need.

All public repos here are dual-licensed under **MIT OR Apache-2.0** (the standard Rust ecosystem split). Proprietary modules are not published in this org.

## Modules

### Infrastructure

| Repo | Purpose |
| ---- | ------- |
| [`ci`](https://github.com/polaris-trade/ci) | Reusable GitHub Actions workflows shared by every Rust module: `rust-ci`, `pr-title`, `release` (via `release-plz`), and a `msrv-bump` dispatcher that fans PRs out to every downstream module. |
| [`_template-rs`](https://github.com/polaris-trade/_template-rs) | `cargo-generate` template for spinning up a new Rust module. Ships CI stubs, MSRV pin, MCP servers, `lat.md/` scaffold, `release-plz` config, git hooks, and dual license out of the box. |

### Transport layer

Low-level networking primitives. Split by backend so each can pin a different feature set (async runtime, syscall interface, kernel bypass).

| Repo | Backend | Notes |
| ---- | ------- | ----- |
| [`transport-core`](https://github.com/polaris-trade/transport-core) | (none) | Shared traits, error types, address parsing. Every backend depends on this. |
| [`transport-tokio`](https://github.com/polaris-trade/transport-tokio) | `tokio` | Portable async runtime. |
| [`transport-mio`](https://github.com/polaris-trade/transport-mio) | `mio` | Raw event loop, no async runtime. |
| [`transport-io-uring`](https://github.com/polaris-trade/transport-io-uring) | `io_uring` | Linux only. Targets zero-copy paths. |
| [`transport-afxdp`](https://github.com/polaris-trade/transport-afxdp) | `AF_XDP` | Linux kernel-bypass sockets. |
| [`transport-dpdk`](https://github.com/polaris-trade/transport-dpdk) | DPDK | Full user-space networking. |

### Client protocols

Wire-format implementations of common market-data and order-entry protocols.

| Repo | Protocol |
| ---- | -------- |
| [`client-moldudp`](https://github.com/polaris-trade/client-moldudp) | MoldUDP64 (Nasdaq market-data multicast framing). |
| [`client-soupbintcp`](https://github.com/polaris-trade/client-soupbintcp) | SoupBinTCP (Nasdaq order-entry session layer). |

More clients (ITCH, OUCH, FIX subsets) will be added as they are needed.

## Local tooling setup

Every Rust module in this org expects the same local toolchain. **Only macOS is verified today.** Linux and Windows instructions are placeholders until they can be tested on real hardware.

### macOS (verified)

```bash
# Rust toolchain. Actual version is pinned per module in rust-toolchain.toml.
brew install rustup && rustup default stable

# Test runner and task runner
cargo install cargo-nextest just

# Git hooks and Conventional Commits linter
brew install lefthook convco

# Knowledge-graph tool used across modules
npm install -g lat.md    # or: pnpm add -g lat.md

# Optional profiling helpers
brew install samply
cargo install cargo-flamegraph
```

### Linux (TODO, not tested)

Everything above should have a working equivalent through `apt`, `dnf`, `pacman`, or `cargo install`. `lefthook`, `convco`, and `actionlint` all ship prebuilt static binaries. Verified setup instructions will land here once tested on a real Linux box.

If you already run these on Linux and want to help: open an issue on any repo with the exact commands that worked and I will fold them in.

### Windows (TODO, not tested)

Expected to work through `winget` or `scoop`. Note that some transport backends (`transport-io-uring`, `transport-afxdp`, `transport-dpdk`) are Linux-only by construction and will not build on Windows. Verified instructions will land here once tested.

Same offer as above for contributed setup steps.

## Workspace layout (for contributors)

If you clone every module side by side (recommended for cross-repo work), the layout looks like:

```
polaris-trade/                # local VS Code workspace, not a git repo
  ci/                         # infrastructure: shared reusable CI workflows
  _template-rs/               # infrastructure: module bootstrap template
  transport-core/             # transport: shared traits
  transport-tokio/            # transport: tokio backend
  transport-mio/              # transport: mio backend
  transport-io-uring/         # transport: io_uring backend (Linux)
  transport-afxdp/            # transport: AF_XDP backend (Linux)
  transport-dpdk/             # transport: DPDK backend
  client-moldudp/             # protocol: MoldUDP64
  client-soupbintcp/          # protocol: SoupBinTCP
```

Each folder is its own independent git repo with its own `Cargo.toml`. The parent `polaris-trade/` folder itself is **not** a git repo. It exists only as a VS Code workspace so all modules can be edited in one window. See `config.code-workspace`.

## Licensing

Every public repo in this org is dual-licensed. You may use it under **either**:

- the [MIT license](https://opensource.org/licenses/MIT), **or**
- the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0),

whichever you prefer. This is the same split used by `serde`, `tokio`, `hyper`, and most of the Rust ecosystem.

**Plain-English summary (best effort, not legal advice).** I am not a lawyer. If any of this matters for your use case, get a real one.

- **Yes, anyone can fork any public repo, modify it, and redistribute it,** including commercially. That is the whole point of MIT and Apache-2.0.
- You must keep the original copyright notice and license text in your fork or redistribution.
- No warranty is provided. If it breaks your system, you cannot sue me for damages.
- Apache-2.0 additionally grants an explicit patent license, which is useful if any of the wire protocols implemented here ever turn out to be patent-encumbered.
- Contributions submitted to a public repo are assumed to be offered under the same MIT-OR-Apache-2.0 terms (following Apache 2.0 §5).

**Proprietary modules are not part of this org and are not covered by the licenses above.** They live in separate private repos.

If you spot something that looks legally wrong (bad SPDX identifier, missing NOTICE, mismatched `LICENSE-*` file), open an issue. I would rather correct it than have someone rely on a misunderstanding.

## Status

Early stage. Most repos are scaffolding plus a working CI matrix, without functional code yet. Expect:

- breaking changes and API churn until a `0.1.x` tag lands on each module,
- force-pushes on feature branches,
- missing tests and documentation gaps.

Do not use in production yet. Watch or star a repo if you want a notification when its first tag lands.

## Contributing

Contributions are welcome once the modules have something to contribute to. Ground rules:

- **Conventional Commits.** Enforced locally by `lefthook.yml` (runs `convco` on `commit-msg`) and in CI by the shared `pr-title` workflow.
- **Local git hooks.** Every module ships a `lefthook.yml`. Run `just hooks` (or `lefthook install`) once per clone.
- **Open an issue before large PRs.** Small typo or docs fixes are fine to send directly.
- **No CLA.** Contributions are accepted under the module's stated license.

## Security

If you find a security issue, please **do not** open a public issue. Report it privately through the module's GitHub Security Advisories tab. A formal `SECURITY.md` will land in each module once it reaches a tagged release.

## Contact

Issues on the relevant repo are the fastest route. For anything not tied to a specific module, open an issue against the `.github` meta repo (once it exists) or reach out via the GitHub profile of the org.
