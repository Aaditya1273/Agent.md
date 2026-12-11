# Enforce: rules that hold while the agent runs

`enforce` turns the "never" lines your files already contain into each agent's own permissions. The runtime guard refuses what they forbid and pauses irreversible calls, before the command runs, with no model deciding. `guard` gates the agent's installs, `broker` hands it short-lived credentials, and `pin`, `learn` and `memory` keep the rules alive.

```bash
npx activate-agentmd init               # attach the runtime guard; compile the "never" lines
npx activate-agentmd enforce --write    # "never" lines become block or ask-first permissions
npx activate-agentmd demo               # two minutes, offline: see it pause and refuse
```

## What a "never" line becomes

| You write | The agent gets |
| --- | --- |
| "Never force-push." | `Bash(git push --force:*)` and `Bash(git push -f:*)` denied in Claude Code; a forbidden `prefix_rule` for Codex; the same command rule in the guard's policy, enforced for Cursor and Gemini CLI through the guard hook |
| "Never merge pull requests." | `Bash(gh pr merge:*)` **and** `mcp__<your-github-server>__merge_pull_request`, under the name your `.mcp.json` gives the server; "never merge PRs *that fail CI*" is a rule about which PRs and stays with the model |
| "Do not approve your own PRs." | `gh pr review --approve` and the GitHub MCP review tools |
| "Never edit `CHANGELOG.md`." | `Edit(./CHANGELOG.md)`, and in the guard also `echo >> CHANGELOG.md`, `sed -i`, `tee`, `cp … CHANGELOG.md`, `rm`, `git checkout -- CHANGELOG.md` |
| "Never read `.env`." | `Read(./.env)`, and in the guard also `cat .env`, `grep KEY .env`, `source .env`, `cp .env /tmp`, `curl -d @.env …` |
| "Never run X without approval." | the same rules as *ask-first* instead of deny |
| `Network: github.com, *.npmjs.org, pypi.org` | the guard's egress allowlist: a URL in a shell command, a new or changed git remote, a package index or registry flag, an API base URL set in the environment, a scp target or the url of a fetch tool is refused for any other host, by name, at call time. An entry covers its subdomains; local addresses always pass |

`enforce --check` fails CI when a written rule has no permission behind it, judged against the agents the repository configures. Scored on 570 hand-labelled rules from 72 public repositories: 76 of the 130 enforceable ones compile, with no false compilation.

## One policy for the organisation

Put `.agentmd/org.json` in your organisation's `.github` repository:

```json
{
  "version": 1,
  "rules": ["Never force-push.", "Never merge pull requests."],
  "banned": { "servers": ["evil-mcp@1.0.0", "ghcr.io/x/y"], "files": ["sha256:…"] },
  "network": { "allow": ["github.com", "*.npmjs.org", "pypi.org"] }
}
```

Every repository in the organisation inherits it at check time, read live from the `.github` repository, never from a copy an agent could edit. `rules` compile into each repo's permissions under that repo's own server names; `banned` is the kill switch: an MCP server (by package, `name@version`, image or host) or a file (by hash) on the list fails `lock --check` in every repo, is denied whole (`mcp__<name>`) for Claude Code and the guard, and fails the Autopilot check on any pull request that brings it in; `network.allow` caps every repo's `Network:` line, which can only narrow it. `AGENTMD_ORG_POLICY=<path|url>` points `enforce` and `lock --check` at another copy, for tests and mirrors.

## What the guard refuses without being asked

- **The lock gate.** An MCP server whose configuration no longer matches `agentmd.lock` (a swapped package, a new server, an edited `.mcp.json`) has every tool call refused until a person reviews the change and re-locks. The host already spawned the server; its tools are not used.
- **The default denylist.** `curl … | sh`, `wget … | bash`, `bash <(curl …)`, `eval "$(curl …)"` and `base64 -d | sh` pause for a person in every repository.
- **The release-age gate.** An install that resolves to a version published under 48 hours ago is refused (`AGENTMD_MIN_AGE_HOURS`; 0 turns it off; a registry that cannot be reached never blocks). That window is where a compromised maintainer's upload sits before anyone has read it.
- **Tampering.** The compiled policy lists the deny rules `.claude/settings.json` must keep; when one disappears mid-session, the guard still refuses the call and tells the person on every call until the file is restored. A tool input that repeats a JSON key is refused as ambiguous.
- **Memory provenance.** Every `Write` to a memory file gets a provenance line (agent, session, time, not reviewed by a person), so a poisoned note cannot pass for the user's words.
- **The ledger.** Every decision, allowed or not, is one line of a SHA-256 hash chain on the machine (`~/.agentmd/guard/t/local/audit.jsonl`); a person's approval is its own link. `agentmd-guard ledger` lists, `ledger verify` walks the chain, `ledger replay` writes a self-contained HTML timeline. Arguments appear as a hash: the page proves what was decided, not what was typed.

# 🚦 The runtime guard

`init` attaches it as a hook wherever the host runs one before a tool call, after checking its SHA-256:

| Agent | Hook | File |
| --- | --- | --- |
| Claude Code | `PreToolUse` | `.claude/settings.json` |
| Gemini CLI | `BeforeTool` | `.gemini/settings.json` |
| Cursor (editor and `cursor-agent`) | `preToolUse` | `.cursor/hooks.json` |

Stages, in order: self-protection (the agent cannot approve its own refusal or edit the controls that govern it), the repo's rules (`.agentmd/policy.json`, compiled from your "never" lines), declared intent, irreversible actions (pause), credential exfiltration through recognised network commands, supply chain (look-alike package names paused with no network), cost, and memory. An allowed call returns no decision, so the host's own approval settings still apply. No model anywhere in the guard; the hook takes 3.8–4.9 ms at p50 end to end, signed receipt included (Linux x86_64, 12 CPUs).

```bash
npx activate-agentmd allow                  # a person approves the call it paused
npx activate-agentmd receipts               # the signed refusals
npx activate-agentmd impact                 # what it has done in this project
npx activate-agentmd scan                   # credentials an agent here could read (values never shown)
```

Offline, on 12,150 real dependency names from 71 repositories, the look-alike check pauses 5; it catches 9 of 51 documented historical squats, so keep the online install gate (`guard --install`) on as well.

# 📌 `pin`, ⛔ `enforce`, 🧠 `learn`, `memory`

- **`pin`** picks the explicit rules first (mark one `<!-- pin -->` or put it under a `## Pinned` heading), then the "never" lines, then the "must" lines, inside a token budget (`--budget`, default 600), and prints them back on every `SessionStart` after compaction or resume. Claude Code already re-reads the root `CLAUDE.md` after `/compact`; `pin` matters for nested `CLAUDE.md` files and path-scoped rules, which return only on demand. Claude Code only.
- **`enforce`** maps one-reading "never" lines to `permissions.deny`. Ambiguous lines stay prose and are reported, never guessed. `--check` exits 1 when a mappable rule is not enforced.
- **`learn`** reads your Claude Code session logs on your machine, groups corrections that say the same thing, and proposes the ones you gave more than once. It also reads the runtime guard's refusal log: the same refusal three times in a project means the agent does not know the rule, so it proposes one ("Never run `terraform destroy`."). `--write` appends them and compiles them with `enforce`. `--pr` makes the same change in a temporary git worktree off the default branch, pushes `agentmd/learned-rules-<date>` and opens a pull request listing each rule with its evidence. Session corrections stay on your machine; only rules learned from refusals go in a pull request.
- **`memory on`** is off by default and on per project. When the guard would pause an action and that kind was already refused twice here, with no person approving one since, it blocks it and says how many times and when. A person's approval starts the count over; refusals older than 30 days stop counting. It needs nothing installed (the count comes from the guard's own refusal log); a team can share counts across machines through the memory service (`AGENTMD_MEMORY_URL`).

# 🛡 `agentmd guard`

The gate sits between "the agent read an install command" and "it ran". `guard --install` adds it to `.claude/settings.json` as a `PreToolUse` hook; the Claude Code plugin ships it on. Blocked installs come back to the agent with the reason, so it fixes the command or asks you.

```mermaid
sequenceDiagram
    participant A as Agent
    participant G as agentmd guard
    participant R as npm / PyPI / OSV
    A->>G: pip install reqeusts
    G->>G: shape check against your manifests and widely installed names
    G->>R: does it exist? how old? how used? known-vulnerable pin?
    G-->>A: blocked: reqeusts looks like requests but is not it
    A->>G: pip install requests
    G-->>A: allow
```

# 🔑 `agentmd broker`

```bash
npx activate-agentmd broker run --aws -- claude      # 15-minute AWS credentials, long-lived keys hidden
npx activate-agentmd broker run --github-app 123 --github-key app.pem --github-repo you/api -- claude
npx activate-agentmd broker run -- codex             # just hide long-lived credentials
```

AWS gets a session policy that denies 29 destructive or escalating actions, enforced by AWS (verified on a real account: `dynamodb delete-table` refused "with an explicit deny in a session policy"). GitHub gets a one-hour App token for one repository, never with administration, secrets or workflow permissions; GCP an impersonated service account token, 10–60 minutes; Azure an access token without the refresh token. Logins are out of reach with bubblewrap on Linux and Seatbelt on macOS; Windows gets a fresh, empty user profile, which is not a sandbox, and the run says so. Tokens are never printed. Details: [docs/cli.md](cli.md#broker).

---

[← Docs](README.md)
