# Polaris Trade

_(Yes, "Polaris Trade" is just a placeholder — I haven't landed on a real name yet. Once I do, expect the repos, tags, and this doc to get renamed.)_

This is the umbrella project for a handful of low-latency Rust crates for market-data ingestion and trading protocols. I've split it into a bunch of small, independent repos instead of one big monorepo, mostly because:

- each layer can move at its own pace and tag releases independently
- open-source and proprietary pieces need different visibility, and mixing them in one repo makes that awkward
- people should only have to pull in the parts they actually need

Every **public** repo here is dual-licensed MIT OR Apache-2.0 — the usual Rust-ecosystem choice. The proprietary bits live in the same org, but as private repos that only invited contributors and customers can see.

## What's here

### Infrastructure

| Repo                                                            | What it does                                                                                                                                                                                            |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`ci`](https://github.com/polaris-trade/ci)                     | Shared GitHub Actions workflows used by every Rust module — `rust-ci`, `pr-title`, `release` (via release-plz), plus an `msrv-bump` dispatcher that fans a PR out to every downstream module.           |
| [`_template-rs`](https://github.com/polaris-trade/_template-rs) | The cargo-generate template I use to bootstrap a new module. Comes with CI stubs, an MSRV pin, MCP servers, a `lat.md/` scaffold, release-plz config, git hooks, and the dual license already wired up. |

### Transport layer

The low-level networking primitives, split by backend so each one can pin its own feature set (async runtime, syscall interface, kernel bypass, whatever).

| Repo                                                                  | Backend | Notes                                                                         |
| --------------------------------------------------------------------- | ------- | ----------------------------------------------------------------------------- |
| [`transport-core`](https://github.com/polaris-trade/transport-core)   | none    | Shared traits, error types, address parsing. Everything else depends on this. |
| [`transport-tokio`](https://github.com/polaris-trade/transport-tokio) | tokio   | The portable, async-runtime option.                                           |
| [`transport-mio`](https://github.com/polaris-trade/transport-mio)     | mio     | Raw event loop, no async runtime involved.                                    |

The faster stuff — `io_uring`, `AF_XDP`, `DPDK` — is reserved for the commercial modules and isn't available publicly.

### Client protocols

Session-layer protocols based on [NASDAQ](https://data.nasdaq.com/market-data-specifications)'s specifications

| Repo                                                                      | Protocol                                                                                  |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [`client-moldudp`](https://github.com/polaris-trade/client-moldudp)       | MoldUDP64 — the Nasdaq UDP multicast framing used by ITCH feeds.                          |
| [`client-soupbintcp`](https://github.com/polaris-trade/client-soupbintcp) | SoupBinTCP — the Nasdaq TCP session layer used by both ITCH feeds and OUCH (order entry). |

## Setting up locally

Every module in this org assumes the same toolchain. Fair warning: **I've only actually tested this on macOS.** The Linux and Windows sections below are incomplete.

### macOS

```bash
# Rust toolchain — exact version is pinned per-module in rust-toolchain.toml
brew install rustup && rustup default stable

# test runner + task runner
cargo install cargo-nextest just

# git hooks + commit linter
brew install lefthook convco

# knowledge-graph tool used across modules
npm install -g lat.md    # or pnpm add -g lat.md

# optional profiling tools
brew install samply
cargo install cargo-flamegraph
```

### Linux (untested — help wanted)

I'd expect all of the above to have an `apt`/`dnf`/`pacman`/`cargo install` equivalent. `lefthook`, `convco`, and `actionlint` all ship static binaries, so that part should be easy. I'm in a middle of moving out so my workstation is not ready yet.

If you've got this running on Linux already, open an issue with the commands that worked and I'll fold them in.

### Windows (also untested)

Probably works through `winget` or `scoop`. Same deal as Linux — I'll write real instructions once someone (possibly me) verifies them.

## If you're cloning everything

For cross-repo work I'd recommend cloning every module side by side:

```
polaris-trade/                # local VS Code workspace, not a git repo itself
  ci/
  _template-rs/
  transport-core/
  transport-tokio/
  transport-mio/
  client-moldudp/
  client-soupbintcp/
```

Each folder is its own repo with its own `Cargo.toml`. The `polaris-trade/` parent folder is just a VS Code workspace (see `config.code-workspace`) — it's never itself a git repo.

## Licensing

Public repos are dual-licensed. Use them under whichever you prefer:

- [MIT](https://opensource.org/licenses/MIT), or
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

same split as serde, tokio, hyper, and most of the Rust world.

I'm not a lawyer, so take the following as a rough summary rather than legal advice:

You can fork, modify, and redistribute any public repo here, commercial use included — that's the point of picking these licenses. Keep the original copyright notice and license text when you do. There's no warranty; if something breaks in your system, that's on you, not me. Apache-2.0 also comes with an explicit patent grant, which matters if any of these wire protocols end up being patent-encumbered somewhere down the line. Anything you contribute to a public repo is assumed offered under the same MIT-OR-Apache-2.0 terms (per Apache 2.0 §5) — no separate CLA involved.

Proprietary modules sit in the same org as private repos and aren't covered by any of this — access is invite-only rather than public. So: if you can see a repo, it's dual-licensed as above. If you can't, it's either commercial or just not public yet.

Spot something legally off — wrong SPDX tag, missing NOTICE, mismatched LICENSE file? Open an issue. I'd rather fix it than have someone rely on a mistake.

## Where things stand

Early days. Most repos are scaffolding with a working CI matrix and not much actual functionality yet. Expect breaking changes, force-pushes to feature branches, and gaps in tests and docs until each module hits its first `0.1.x` tag.

Don't put this in production yet. Watch or star a repo if you want to know when that changes.

## Contributing

Happy to take contributions once there's something worth contributing to. A few ground rules: commit messages follow Conventional Commits (enforced locally via `lefthook.yml` running `convco`, and in CI via the shared `pr-title` workflow); run `just hooks` (or `lefthook install`) once per clone to get the git hooks set up; open an issue before sending a large PR, though small typo/docs fixes are fine to send straight away; and there's no CLA — contributions are accepted under whatever license the module already uses.

## Security

Found a security issue? Please don't open a public issue for it — use the module's GitHub Security Advisories tab instead. A proper `SECURITY.md` will land in each module once it has a tagged release.

## Contact

Opening an issue on the relevant repo is the fastest way to reach me. For anything that doesn't belong to a specific module, use the `.github` meta repo once it exists, or find me through the org's GitHub profile.
