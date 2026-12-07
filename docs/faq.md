# FAQ

## How do I scan `CLAUDE.md` and `AGENTS.md` for secrets and prompt injection?

Run `npx activate-agentmd lint` in the repository, or `npx activate-agentmd audit owner/repo` for any public GitHub repository without cloning it. It checks every file an agent reads (instruction files, Cursor and Copilot rules, `SKILL.md` and the scripts beside it, hooks, memory files, MCP configs) with 31 deterministic checks, exits 1 on an error, and writes SARIF for GitHub code scanning. See [check.md](check.md).

## How do I stop Claude Code from running a command my `CLAUDE.md` forbids?

A "never" line is advice until something refuses the command. `npx activate-agentmd enforce --write` turns lines such as "Never force-push" into Claude Code `permissions.deny` (and Codex rules), and `npx activate-agentmd init` attaches the runtime guard as a `PreToolUse` hook that refuses the command, cites the line and signs the refusal. The guard parses the whole shell line, so `bash -c`, `sudo` and flags in any position do not hide it. See [enforce.md](enforce.md).

## How do I pin MCP server versions and stop a malicious MCP server?

`npx activate-agentmd lock` writes `agentmd.lock`, which records the exact package, version and registry integrity (or Docker digest) each MCP server runs, plus a hash of every file an agent reads. `lock --check` in CI fails the pull request that swaps a server, leaves one unpinned (`@latest`, no version, a range), or runs a release OSV lists as malicious. `--strict` also fails `npx` and `uvx` launchers, which fetch dependencies at every start. See [lock.md](lock.md).

## How do I keep secrets out of `.claude/settings.local.json`?

Claude Code's "Yes, and don't ask again" saves the full approved command, credentials included, into `.claude/settings.local.json`. `lint` reports a secret in a saved permission rule, and `local-settings-shared` warns when that file is not git-ignored. Rotate the key, delete the rule, and add the file to `.gitignore`.

## Is Agent.md the same as `AGENTS.md`?

No. `AGENTS.md` is a file format that coding agents read. Agent.md (npm package `activate-agentmd`) is a security tool that checks `AGENTS.md`, `CLAUDE.md` and the other files agents read, and enforces what they say.

## How is it different from other agent-config linters?

Most tools in this space lint the files. Agent.md lints them too, then enforces their rules while the agent runs (permissions and a runtime hook), pins what agents read and run in a lockfile, and gates the pull requests that change them. No model decides anything, and precision is measured on real repositories before each release.

## Is this a replacement for `CLAUDE.md` / `AGENTS.md` / Cursor rules?
No. Those are file formats. Agent.md checks what's in them, keeps them true to your code, and turns the rules into controls.

## Isn't a linter a one-time fix?
The files are read on every prompt and change on every PR. The runtime guard runs on every tool call, `pin` on every compaction, `guard` on every install, `ci` on every pull request, `learn` whenever you repeat yourself or the guard keeps refusing the same thing, `lint` whenever a dependency or path moves.

## Does it paste 30 standards into every prompt?
No. Only version pins are always on. Standards load on demand, when the agent opens a matching file.

## Does `lint` need Agent.md installed in the repo?
No. `npx activate-agentmd lint` works on any repository with any agent instruction files.

## What does the runtime guard do when the agent tries something irreversible?
It pauses the call and tells the agent why; a person approves it with `agentmd allow` or it does not run. A call your `AGENTS.md` or `CLAUDE.md` forbids is refused, citing the line. Every refusal is signed, so anyone can check it later with `verify`.

## Will it slow my agent down?
The runtime guard's hook takes 3.8–4.9 ms at p50 end to end (Linux x86_64, 12 CPUs), and the install gate about 39 ms; `pin` stays inside the token budget you give it.

## Does anything leave my machine?
`init`, `install`, `link`, `pins`, `lint`, `pin`, `enforce`, `learn`, `memory`, `digest`, `cost`, `sbom`, `bundle`, `review --fast` and the runtime guard run locally. `lint --online` and `guard` ask npm, PyPI and OSV about package names only. `verify` asks GitHub for a signer's public signing keys unless `--offline`. `broker` asks AWS, GitHub, GCP or Azure for the short-lived token, and `learn --pr` pushes a branch to your own remote. `review` (model mode), `extract` and `test` send the diff or evidence to the Anthropic API under your own key. Anonymous usage counters are **off by default** and opt-in (`agentmd telemetry`).

## Does a pin actually change what a model writes?
That is the right question, and it is being measured rather than assumed. Pins matter most when the model's training predates the version you run. Results are published once they repeat on a second model.

---

---

[← Docs](README.md)
