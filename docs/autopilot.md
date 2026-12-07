# Gate pull requests: Autopilot and CI

## Agent.md Autopilot, the GitHub App

**[Agent.md Autopilot](https://github.com/apps/agent-md-autopilot), the GitHub App.** Install it once and it works by itself:
it leaves one comment on every pull request (the problems for your agents, or an all-clear), holds the PRs your AI agents
open to the rules your `AGENTS.md` and `CLAUDE.md` already state, turns the corrections your reviewers keep giving into rules,
opens a PR that makes each new "never" rule a real permission (a block, or an ask-first when the rule allows an exception),
and fails a PR that changes what AI reviewers read when no maintainer approved it.
Deterministic checks; no model decides anything.
**[Install on GitHub](https://github.com/apps/agent-md-autopilot/installations/new)** · [Dashboard](https://app.agentmd.tech)

Only owners, members and collaborators count as approvals for that gate, and as reviewers whose corrections become rules.

## Your own CI

```yaml
name: agentmd
on: [pull_request]
permissions:
  contents: read
jobs:
  agentmd:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npx --yes activate-agentmd lint                    # secrets, injection, drift, stale pins
      - run: npx --yes activate-agentmd review --base origin/${{ github.base_ref }} --fast --fail-on=high
      # - run: npx --yes activate-agentmd enforce --check      # optional: every mappable "never" is enforced
      # - run: npx --yes activate-agentmd cost --budget 1500   # optional: always-on tokens stay under budget
```

Zero tokens, no API key, nothing leaves the runner. Upload `lint --sarif` to GitHub code scanning to see findings inline. `npx activate-agentmd ci --write` generates this workflow for you.

---

# 🗞 `agentmd digest`

```bash
npx activate-agentmd digest                  # the last 7 days, as Markdown
npx activate-agentmd digest --days 30 --out digest.md
```

What the runtime guard stopped (by kind, with the command words), rules learned and repeats ready to become rules, enforceable rules in force for Claude Code, Codex and the guard, sandboxed broker runs, and lint findings now. Counts from local logs only; nothing is estimated. Put it in a Monday cron and paste it where the team reads.

`notify --set <webhook>` posts each guard refusal to Slack, Discord or any https webhook as it happens: the kind of action and the reason, never the arguments. The agent cannot switch it off.

---

[← Docs](README.md)
