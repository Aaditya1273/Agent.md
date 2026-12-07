# Enforce: rules that hold while the agent runs

`enforce` turns the "never" lines your files already contain into each agent's own permissions. The runtime guard refuses what they forbid and pauses irreversible calls, before the command runs, with no model deciding. `guard` gates the agent's installs, `broker` hands it short-lived credentials, and `pin`, `learn` and `memory` keep the rules alive.

```bash
npx activate-agentmd init               # attach the runtime guard; compile the "never" lines
npx activate-agentmd enforce --write    # "never" lines become block or ask-first permissions
npx activate-agentmd demo               # two minutes, offline: see it pause and refuse
```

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
