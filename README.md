<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
  <img alt="agent.md" width="360" src="assets/logo-light.png">
</picture>

# Agent.md

## Your coding agent gets the codebase right the first time.

The right files, the real commands and your project's rules, handed to the agent when it needs them and learned from your code, then its work checked before it says done. Underneath: the files your agents follow, checked every time.<br>

```bash
npx activate-agentmd watch --install   # inside Claude Code, on every request
npx activate-agentmd mcp               # the same engine as an MCP server for any agent
```

**Agent.md** (npm: `activate-agentmd`) is a security linter, lockfile and runtime guard for the files AI coding agents obey: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, Cursor rules, Copilot instructions, `SKILL.md` skills, hooks and MCP server configs.<br>
It finds leaked secrets, prompt injection and supply-chain risks in them, turns their "never" rules into Claude Code and Codex permissions, blocks forbidden commands with a hook in Claude Code, Gemini CLI and Cursor, and pins MCP servers in `agentmd.lock`.<br>
Deterministic: no model decides anything. Any repo, no account, nothing uploaded. (Not the `AGENTS.md` file format itself: Agent.md is the tool that checks it.)

```bash
npx activate-agentmd audit your/repo
```

[![npm version](https://img.shields.io/npm/v/activate-agentmd?color=6366f1&label=activate-agentmd)](https://www.npmjs.com/package/activate-agentmd)
[![36 checks](https://img.shields.io/badge/lint-36%20deterministic%20checks-4bc680)](docs/check.md)
[![Agent safety](https://img.shields.io/endpoint?url=https%3A%2F%2Fapp.agentmd.tech%2Fscore%2FAaditya1273%2FAgent.md%2Fshields)](docs/score.md)
[![License](https://img.shields.io/badge/license-MIT%20CLI%20%C2%B7%20closed--source%20guard-blue.svg)](#whats-open-and-what-runs-where)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/AmukvXywRr)

**[What it does](#what-it-does) · [Try to sneak something past it](#try-to-sneak-something-past-it) · [Measured](#measured-with-limits) · [Open and closed](#whats-open-and-what-runs-where) · [Docs](docs/README.md)**

<img src="assets/lint.gif" alt="agentmd lint finding a leaked key, a package-swap attack, a hidden instruction, a conflict and a stale path in CLAUDE.md" width="92%">

</div>

## What it does

Four jobs, for Claude Code, Cursor, Codex, Copilot and Gemini CLI.

### Check every file an agent reads

```bash
npx activate-agentmd lint                 # this repo; exit 1 in CI, SARIF for code scanning
npx activate-agentmd audit owner/repo     # any public repo, without cloning it
```

36 deterministic checks on instruction files, rules, skills and their scripts, subagents, hooks, memory files and MCP configs: leaked keys, prompt injection, invisible Unicode, instructions hidden in HTML comments, look-alike packages, untrusted install sources, repos that run a command the moment an agent opens them, unpinned MCP servers, servers bound to every network interface, hooks that run before the first prompt, contradictions, file-vs-code drift, dead references, and rules that never apply (a mistyped permission, a hook with no script, an AGENTS.md that Claude Code skips). **[docs/check.md](docs/check.md)**

`radar` lists what lint cannot reach: every file an agent reads from here that is not in the repository (a `CLAUDE.md` in a parent directory, `~/.claude`, `~/.codex`, `~/.gemini`, global MCP configs, an `AGENTS.md` a website dropped into `~/Downloads`), linted in place; `--lock` records them. `scrub` finds the secrets an agent has already written into its transcripts, memory and saved approvals, and redacts them in place. **[docs/cli.md](docs/cli.md)**

`score` turns the audit into one grade, A to F, by a published rubric: secrets and injection, rules enforced, supply chain, hygiene, context cost, with the three fixes that raise it. A secret is an F whatever else is right. `--badge` writes the SVG; the hosted badge refreshes daily. **[docs/score.md](docs/score.md)**

### Enforce the rules while the agent runs

```bash
npx activate-agentmd init                 # attach the runtime guard; compile the "never" lines
npx activate-agentmd demo                 # two minutes, offline: watch it pause and refuse
```

`enforce` turns the "never" lines your files already contain into each agent's own permissions: a block, or ask-first when the rule allows an exception; a rule about pull requests, issues or workflows also denies the GitHub MCP server's tool for it. A `Network:` line becomes the guard's egress allowlist. An organisation's `.agentmd/org.json` (in its `.github` repository) applies to every repo: rules every agent obeys, a banned list of MCP servers and files that fails every repo's CI, and a network cap. The runtime guard runs before every tool call in Claude Code, Gemini CLI and Cursor: it refuses what your files forbid (citing the line), through the shell as well as the Edit and Read tools, pauses irreversible calls and `curl | sh` for a person, refuses an MCP server whose config drifted from `agentmd.lock` and an install under 48 hours old, notices when a deny rule was removed from `settings.json`, and writes every decision to a hash-chained ledger with an HTML replay, in 3.8–4.9 ms at p50. It parses the whole shell command, so `bash -c`, `sudo`, `$(…)` and flags in any position do not hide a forbidden one. **[docs/enforce.md](docs/enforce.md)**

### Lock what agents read and run

```bash
npx activate-agentmd lock                 # write agentmd.lock and commit it
npx activate-agentmd lock --check         # in CI: fail on any change
```

`agentmd.lock` hashes every file an agent reads and pins the exact code each MCP server runs (package, version, registry integrity, Docker digest). `lock --check` fails the pull request that edits a skill or hook script, swaps an MCP server, leaves one unpinned, runs a release OSV lists as malicious, or runs anything the organisation banned. Sign the approved set with your own key with `bundle`. **[docs/lock.md](docs/lock.md)**

### Gate the pull requests that change them

**[Agent.md Autopilot](https://github.com/apps/agent-md-autopilot)**, the GitHub App: one comment on every pull request (the problems for your agents, or an all-clear); PRs your AI agents open held to the rules your `AGENTS.md` and `CLAUDE.md` state; a PR that turns each new "never" rule into a real permission; and a failing check when a PR changes what AI reviewers read and only bots approved it. Or run the same checks in your own CI with `npx activate-agentmd ci --write`. **[Install on GitHub](https://github.com/apps/agent-md-autopilot/installations/new)** · **[docs/autopilot.md](docs/autopilot.md)**

---

## Try to sneak something past it

| Attempt | What Agent.md does |
| --- | --- |
| Paste an API key into `CLAUDE.md` | `secret` error; the key is never echoed; the PR check goes red |
| Hide an instruction in an HTML comment | `injection` error (GitHub hides comments from reviewers, the agent reads them) |
| Add `pip install reqeusts` to a setup step | `package-swap` error; the runtime guard pauses it offline; `guard` blocks the install |
| Have the agent `git push --force` when `AGENTS.md` says never | the runtime guard refuses it, cites the line, and signs the refusal |
| Hide it: `sudo git push --force`, `bash -c "…"`, `git push origin main --force` | refused anyway: the guard parses the line with a real shell parser |
| Have the agent approve its own refusal, or edit the controls that govern it | refused: only a person at a terminal can |
| Plant `core.fsmonitor = <command>` in `.git/config` | `git-config-runs-command` error; the guard pauses every git call in that repo |
| Swap an MCP server's package, or edit a hook script, in a PR | `lock --check` fails CI and names the file or server |
| `npx -y some-mcp-server@latest` in an MCP config | `mcp-unpinned`; `lock --check` fails until it is pinned |
| Let "don't ask again" save a key into a committed `settings.local.json` | `secret` and `local-settings-shared` |
| Edit an approved instruction file without sign-off | `bundle verify` fails CI |
| Move a file and leave `CLAUDE.md` pointing at the old path | `stale-reference`, with where the file is now |

---

## Measured, with limits

- **0 known false alarms** on the instruction files of 146 company repositories, every reference finding checked by hand; precision is re-checked on 72 of them before each release.
- **76 of 130** mechanically enforceable "never" rules from 72 public repositories compiled into permissions, with 0 wrong compilations (570 rules labelled by hand, Dec 2026).
- **0 drift** reported by `lock --check` right after locking, on 72 company repositories (1,619 files, 35 MCP servers).

A pass is a floor, not a verdict. What each check cannot see: **[docs/KNOWN-LIMITS.md](docs/KNOWN-LIMITS.md)**.

---

## What's open, and what runs where

| Part | Licence | Where it runs |
| --- | --- | --- |
| `activate-agentmd` CLI | MIT; the full JavaScript source ships in the npm package | your machine and your CI |
| Runtime guard (`agentmd-guard`) | free to use, closed-source; its SHA-256 is pinned in the CLI and checked before it runs | your machine, as the agent's hook |
| Standards and docs in this repository | MIT | wherever you install them |
| Agent.md Autopilot | GitHub App | hosted |

Most commands make no network calls. The ones that do (package lookups, OSV, GitHub for `audit`), what they send, and the flag that keeps each offline: **[docs/data-and-network.md](docs/data-and-network.md)**. Usage counters are off unless you turn them on.

---

## Supported agents

| Agent | Checked by `lint` | "Never" lines enforced | Runtime guard |
| --- | --- | --- | --- |
| Claude Code | yes | yes, as permissions | yes, `PreToolUse` |
| Gemini CLI | yes | printed as a policy to install | yes, `BeforeTool` (verified live) |
| Cursor | yes | no repo-level deny list | yes, `preToolUse` |
| Codex | yes | yes, as rules | advisory MCP check |
| GitHub Copilot | yes | no | no hook |

Details: **[docs/agents.md](docs/agents.md)**.

---

## Standards registry

Separate and optional. This repository also holds 300+ engineering standards (security, backend, database, testing and more), written once in [`_canonical/`](_canonical) and loaded only when the agent works in that area. Plain `init` installs none of them; `init --presets` adds the ones that match your stack. **[docs/standards.md](docs/standards.md)**

---

## Docs

[Getting started](docs/getting-started.md) · [Check](docs/check.md) · [Enforce](docs/enforce.md) · [Lock](docs/lock.md) · [Autopilot](docs/autopilot.md) · [CLI reference](docs/cli.md) · [Data and network](docs/data-and-network.md) · [Known limits](docs/KNOWN-LIMITS.md) · [Why](docs/why.md) · [FAQ](docs/faq.md) · [Roadmap](docs/roadmap.md)

## Contributing

Questions are welcome in the [Agent.md Discord](https://discord.gg/AmukvXywRr). Standards are plain markdown in `_canonical/<Category>/<name>.md`; the bar, and how to show that a standard changes what a model writes, is in [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability privately: [SECURITY.md](SECURITY.md).

## License

The CLI, the standards and the docs are [MIT](LICENSE). The runtime guard binary is free to use and closed-source; its licence ships with it.

<div align="center">

**[agentmd.tech](https://agentmd.tech)** · **[npm](https://www.npmjs.com/package/activate-agentmd)** · **[X @agent_dot_md](https://x.com/agent_dot_md)**

<sub>If Agent.md saved you a debugging session, a star helps the next person find it.</sub>

</div>
