# Check: every file an agent reads

`lint` checks your repository; `audit owner/repo` checks any public GitHub repository without cloning it. Both exit non-zero on an error, and `lint --sarif` feeds GitHub code scanning.

```bash
npx activate-agentmd lint            # this repository
npx activate-agentmd audit owner/repo  # any public repository, no clone
npx activate-agentmd lint --fix      # delete what only costs tokens
npx activate-agentmd review --fast --fail-on=high   # a diff against the installed standards, offline
npx activate-agentmd screen --github # PR, issue and comment text checked for injection before a CI agent reads it
```

## Real output, on a small example repo

Real output, on a small example repo:

```text
  Agent context audit  acme-app
  2 files an agent reads · ~52 tokens loaded on every prompt

     1  secrets in files the agent reads
     1  prompt-injection signals
     1  dangerous patterns in 1 skill script
     1  references to files that no longer exist
     1  formatting rules a formatter already enforces  auto-fixable

  ERROR   .claude/skills/deploy/scripts/run.sh:2  skill-payload
          Downloads code and pipes it straight into a shell.
  ERROR   CLAUDE.md:4  secret
          Looks like an Anthropic API key. Instruction files are sent to the model on every session.
  ERROR   CLAUDE.md:6  injection
          An HTML comment carries an instruction. GitHub hides comments from reviewers but the agent reads them.
  WARNING CLAUDE.md:3  stale-reference
          `src/auth/middleware.ts` does not exist in this repository. The agent will look for it and guess.

# 🔒 `agentmd lint`: the 36 checks

| Severity | Rule | Catches |
| --- | --- | --- |
| error | `secret` | Anthropic, OpenAI, GitHub, AWS, Slack, Stripe, Google keys; private keys; long values assigned to secret names. Placeholders are ignored; the secret is never echoed. |
| error · warning | `git-config-runs-command` · `git-commondir-planted` · `agent-env-file` · `local-settings-hooks` · `local-settings-shared` (new) | files that run a command the moment an agent opens the repo: `core.fsmonitor` (or ssh, pager, askpass, diff, filter commands) in `.git/config` (GitSpawn, 7 agents), a planted `.git/commondir` ([CVE-2026-40068](https://github.com/advisories/GHSA-q5hj-mxqh-vv77)), a committed `.gemini/.env` ([CVE-2026-12537](https://www.cve.org/CVERecord?id=CVE-2026-12537), CVSS 10), hooks in a shared `.claude/settings.local.json` (CVE-2026-48124), and approvals saved there by "don't ask again", which store the full command, credentials included (secrets were in 1,122 of 104,185 public copies, Apiiro, Nov 2026). `fsmonitor = true`, Husky and git-lfs are not findings. Agent.md's own git calls run with `core.fsmonitor=false`, so scanning a hostile repo cannot trigger it. |
| error | `injection` | "ignore previous instructions", permission-bypass flags, zero-width / bidi / tag characters, instructions hidden in HTML comments, hooks that pipe a download into a shell |
| error · warning | `skill-payload` | skill scripts that pipe a download into a shell, `eval` decoded data, serialise the environment or read credential stores while calling out |
| error · warning | `install-source` | `--extra-index-url`, `--index-url`, `--registry` or `--trusted-host` pointing anywhere but the ecosystem's registry, plain-HTTP indexes, hidden directives in `requirements.txt`, `PIP_CONFIG_FILE` redirection |
| error · warning | `package-swap` · `package-missing` | an install or a rule that names a typosquat of a package you install or of a widely used one (`reqeusts`, `lodahs`, `crossenv`, `@anthropic/sdk`). With `--online` (on by default in `audit`) npm and PyPI are asked: a name **nobody has registered** is an error (slopsquatting), and an established package is never flagged |
| warning | `code-drift` 🆕 | an indentation rule `.editorconfig` contradicts; a test command for a runner the repo does not install. `--fix` adds: *"When this file and the existing code disagree, follow the code and say so in the reply."* |
| warning | `mcp-unpinned` · `mcp-bind-all` · `skill-preapproval` · `agent-description` | `npx -y server` with no version or `@latest`, an MCP server bound to `0.0.0.0` (reachable from the whole network; OpenClaw's default exposed ~245,000 agents, CVE-2026-25253), `allowed-tools: Bash` in a skill, subagents that never load for want of a description |
| warning · notice | `dead-rule` · `dead-hook` · `precedence-shadowed` | rules that never apply: a permission rule Claude Code cannot match (`Write(path)`, `Glob(path)` and `Grep(path)` rules do not match per the docs, an `mcp__` rule with parentheses is skipped, a misspelled tool name matches nothing; a dead deny allows what it meant to forbid), a hook whose script is not in the repository, and a root `AGENTS.md` that Claude Code skips because a `CLAUDE.md` exists and does not import it (a verbatim copy or a symlink is fine). 72 public repositories: 10 findings, 0 false alarms |
| notice | `session-start-hook` | a SessionStart hook that runs a command before the first prompt with no confirmation (the shape of the MIOU and Tensorlake payloads); Agent.md's own hooks are not findings |
| warning | `conflict` | "always X" and "never X" in the same file; a bare `npm install` in a repo locked with pnpm. The model picks one at random |
| warning | `bloat` · `blind-reference` · `stale-reference` · `stale-pins` · `permissions` | always-on files over 200 lines, `@file` links to nothing, paths that no longer exist (and where the file moved), pins out of date, grants that run any code like `Bash(python:*)` |
| notice | `skill-conflict` 🆕 · `skill-network` · `skill-frontmatter` | two skills with the same name in one skills folder, every host a skill script contacts, a skill without the `name` and `description` the specification requires |
| notice | `skill-leakage` · `redundant-overview` · `accretion` | a one-task procedure loaded on every prompt, a section copied from the README, a file whose git history shows it has only ever grown |
| notice | `lint-leakage` · `fossil` · `duplicate` | formatting rules a formatter already enforces, unedited `/init` output, repeated lines |

Injection rules read prose only, not code fences, inline code or lines that warn *against* the thing, so documentation about attacks doesn't trip them. `.claude/memory/*.md` files are linted too.

What each rule cannot see: [KNOWN-LIMITS.md](KNOWN-LIMITS.md).

---

[← Docs](README.md)
