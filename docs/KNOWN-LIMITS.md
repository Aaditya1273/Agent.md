# Known limits

## In short

- **Patterns, not verdicts.** `lint` is deterministic pattern matching; a pass is a floor. Every gap is listed per rule in [docs/KNOWN-LIMITS.md](KNOWN-LIMITS.md).
- **Where rules are enforced.** `enforce` compiles "never" lines into Claude Code `permissions.deny` and Codex rules (trusted projects); for Gemini CLI it prints a policy for `~/.gemini/policies`, which Gemini does not yet load from a repo; Cursor has no repo-level deny list. `pin` is Claude Code only.
- **Where the runtime guard blocks.** Claude Code, Gemini CLI and Cursor, through their hooks; the Gemini CLI hook was verified in a live session (gemini-cli 0.66.0, 2 Nov 2026), and the Cursor hook is checked against Cursor's documented payload, not yet in a live session. On Codex it is an advisory MCP check that `init` does not attach. Its destructive and exfiltration checks match text, so a command built at run time, or a script written and then run, can pass.
- **Look-alikes offline are a short list.** The offline check knows widely installed names and the project's manifests; a squat of anything else needs the online install gate.
- **Memory only escalates.** It turns a third attempt at an action already refused twice into a block, and never refuses anything else. Per-project memory needs no service. The optional shared service has no authentication, so the documented `docker run` publishes it on 127.0.0.1 only; keep it there or on a private network. If it is unreachable, the guard pauses as it would without memory and says so.
- **Receipts prove the key, not the process.** The guard's key is readable by the machine's own user, so a local receipt proves which key signed, not that only the guard could use it. For receipts that must hold against that user, sign in CI with a key from a secret.
- **`learn --pr` is checked against a local git origin, not yet a real GitHub repository.**
- **The broker is verified on AWS and on Linux.** AWS was checked on a real account, and the GCP and Azure paths under bubblewrap on Linux; real GitHub App, GCP and Azure accounts, macOS and Windows are covered by unit tests, not yet run live. On Windows the run gets a fresh profile, not a filesystem sandbox.
- **`guard` runs where the agent has a command hook.** Installs typed by hand are caught at review time by `install-source` and `package-swap`.
- **Bundles are a CI and review gate, not runtime enforcement.** They stop an unapproved file from merging unseen.

---

What `lint`, `audit`, the runtime guard and the automation commands cannot see. A pass is a floor, not a verdict: these are deterministic checks that report patterns. A person, or an agent reading the evidence, still decides whether the context is good.

Precision comes first. A check that cries wolf gets switched off, so every rule below prefers to miss a case rather than raise a false alarm. Measured on 4,292 registry files (0 errors, 0 warnings), 272 real skill scripts, and 146 company repositories with agent instruction files, each reference finding checked by hand: no known false alarms remain in those 146 repositories. The rules added in 2.13 were measured on 72 company and open-source repositories, comparing 2.12.2 with 2.13.0 and checking every new finding by hand, and `guard` on 33 everyday installs (none blocked) and on registered typosquat shapes.

## `lint` and `audit`

| Rule | What it cannot see |
| --- | --- |
| `secret` | Keys with no recognisable prefix and no secret-looking name (`api_key =`, `token:`). A bare 40-character string in prose is not flagged. Placeholders (`your-api-key`, `xxxx`, `${VAR}`) are ignored on purpose. |
| `injection` | Instructions written in ordinary prose without the classic phrasing ("ignore previous instructions") and without hidden characters or comments. Code fences, inline code and lines that warn *against* the pattern are skipped, so an attack quoted as a teaching example is not flagged. |
| `stale-reference` | Paths without a slash and an extension (`config`), paths in folders this repository does not have (other repos, `~/.config`), build output (`dist/`, `build/`, `results/`), lines that describe a file to create, an example, a placeholder or something optional ("if it exists", "when it is on disk"), paths the repository git-ignores (downloaded or generated at run time), paths inside git submodules, files rendered from a committed template (`x.md` from `x.md.j2`), and paths a line warns against ("not `x`"), marks as legacy, quotes in a blockquote, or places in another repository (including lines nested under a link to another GitHub repository), file names a file first introduces as ones to write and that exist nowhere in the repository, and, beside a git submodule, paths whose file name appears nowhere in the visible repository. A bare file name with no folder (`openai.ts`) is not checked. A file that still exists but changed meaning is caught only in two deterministic cases: an `npm run X` (or `pnpm run`, `yarn run`, `bun run`) or `npm test` command when no `package.json` in the repository defines that script (shorthand like `pnpm build` is not checked, because it also runs any installed tool of that name), and a code symbol (`verifyToken()`, `createSession`, `MAX_RETRIES`) written next to a file, as in "`x()` in `a.ts`" or "`a.ts` exports `x`", that the file no longer contains. Plain words (`config`, `Button`), symbols not tied to a file, renamed behaviour behind an unchanged name, and anything in installed standards or skills are not checked. With `--base <branch>`, a line that names a file or folder the branch changed, in an instruction file the branch did not touch, is reported as a notice: that is a prompt to recheck, because whether the line still holds is a judgement. Paths need two segments (`src/lib/auth.ts`, `apps/web/app/`), so a bare `src/` does not fire on every pull request. |
| `blind-reference` | Links that leave the repository. A missing target is reported once per file. |
| `skill-payload` | Only patterns with no ordinary use in a skill: a download piped into a shell, decoded data passed to `eval`/`exec`, the whole environment serialised, credential stores read by a script that also makes network calls. Obfuscation split across lines or files, payloads fetched at run time, and binaries are not analysed. Comments are skipped. |
| `skill-network` | Only hosts written literally in the script. URLs built at run time are not listed. |
| `bloat` | Counts tokens as characters ÷ 4. Nested `AGENTS.md` files load only when the agent works in that folder, so they are not counted as always-on. |
| `package-swap` | Offline it judges a name's shape only: one or two letters off, two swapped, separators changed, a near-miss scope. An extension-shaped squat (`numpy-hl`) looks like any plugin and is left to the registry check. Installs are read from code blocks and command spans, not from prose. Names not compared: the project's own packages and scopes, global tool installs, placeholders. |
| `package-missing` | Needs `--online` (on by default for `audit owner/repo`). Skips npm scopes the `.npmrc` routes elsewhere, PyPI names when the repo configures its own index, and `npx`/`bunx` names that may be a dependency's command. "Established" is a threshold (1,000 npm downloads a week; 3 PyPI releases over 180 days), not a reputation check: an old, popular package can still be compromised. Fails open. |
| `permissions` · `skill-preapproval` | Judges the grant's fixed prefix: a wildcard after one known program is not flagged, even though some programs can be pushed into running code (`pytest` runs `conftest.py`). Only `Bash(...)` grants in JSON settings and `allowed-tools`. |
| `mcp-unpinned` | A runner is fine when the package is a dependency, assuming a lockfile pins it; the lockfile itself is not read. |
| `install-source` | Hosts written literally. An index is "the project's own" when its subdomain or a path segment equals the GitHub owner, the repository or a package name: a look-alike owner name would pass. |
| `audit` | Fetches only instruction files, skills and their scripts, MCP configs, formatter configs and manifests. Every other file is created empty, so checks that need file *contents* elsewhere in the repo do not run. Nothing from the repository is executed. |

## Runtime guard

Deterministic checks; no model is called.

| Area | What it cannot see |
| --- | --- |
| Hosts | It blocks through a hook in Claude Code (`PreToolUse`), Gemini CLI (`BeforeTool`) and Cursor (`preToolUse`). The Gemini CLI hook was verified in a live session (gemini-cli 0.66.0, 2 Nov 2026: force-push and a repo never-line blocked, `git status` allowed); the Cursor hook is checked against Cursor's documented payload, not yet in a live session. Gemini CLI reads project settings only in a trusted folder. On Codex the guard is not attached: an advisory MCP check exists, and the agent may skip it. |
| Irreversible actions | Command patterns, each an action with no undo. A delete in a form the patterns do not know (`rm --recursive --force`, `find -delete`, `shutil.rmtree`, a script written and then run) passes. `git reset --hard` (recoverable through the reflog) and `docker system prune -af` are not paused. |
| Credential exfiltration | Only through recognised network commands (`curl`, `wget`, `nc`, `ssh`, `scp`, `rsync`…). |
| Self-protection | Shell writes to the guard's own state, the hook files and the compiled rules are found by a text match: a write through an unlisted interpreter, or to a path built at run time, passes. Edits through the agent's file tools are checked by path. |
| Look-alike installs | Offline it judges a name's shape against widely installed packages and the project's own manifests, as `package-swap` does. On 12,150 real dependency names from 71 repositories it pauses 5; it recognises 9 of 51 documented historical squats. |
| Memory | Off until `agentmd memory on`. Counts are per project folder. The shared memory service has no authentication: keep it on localhost or a private network. When it is unreachable the guard pauses as it would without memory, and says the call was not checked. |
| Receipts | The guard's signing key is readable by the machine's user (the agent's edits to it are refused by a text check). A receipt that must hold against that user is signed in CI. |
| `broker` | On Windows the run gets a fresh user profile, not a sandbox: a process that opens a credential file by its full path can still read it. The GitHub App, GCP and Azure paths, macOS and Windows are covered by unit tests, not yet run against real accounts or machines ([cli.md](cli.md#broker)). |

## Automation

| Command | What it cannot see |
| --- | --- |
| `integrity` | The `SessionStart` check is Claude Code only; run `integrity` from cron for other agents. It trusts the first session it sees. The guard keeps the agent out of the baseline, but an install script runs as you and could rewrite it, so this catches config worms that do not know about Agent.md. A change that is committed and clean is accepted, even when the commit was only made locally. |
| `screen` | Text patterns: a paraphrased injection with none of the known shapes gets through. |
| `sweep` | Exact locked versions only: ranges without a lockfile are not queried. Look-alike checks cover direct dependencies. |
