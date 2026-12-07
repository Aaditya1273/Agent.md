# Agent.md docs

Agent.md does four jobs on the files every coding agent reads. Each has one page.

| Job | Page | Commands |
| --- | --- | --- |
| **Check** every file an agent reads | [check.md](check.md) | `lint`, `audit`, `review --fast`, `screen` |
| **Enforce** the rules while the agent runs | [enforce.md](enforce.md) | `init`, `enforce`, the runtime guard, `guard`, `broker`, `pin`, `learn`, `memory` |
| **Lock** what agents read and run, and sign it | [lock.md](lock.md) | `lock`, `integrity`, `sweep`, `sbom`, `bundle`, `receipts`, `verify` |
| **Gate** pull requests | [autopilot.md](autopilot.md) | the Autopilot GitHub App, `ci`, `digest`, `notify` |

Start here: [getting-started.md](getting-started.md).

## Reference

- [cli.md](cli.md): every command and flag
- [agents.md](agents.md): which agents are supported, and how
- [data-and-network.md](data-and-network.md): what is sent where, and how to stay offline
- [KNOWN-LIMITS.md](KNOWN-LIMITS.md): what each check cannot see
- [receipts.md](receipts.md): the signed receipt format
- [automation.md](automation.md) · [team.md](team.md)
- [standards.md](standards.md): the optional standards registry
- [why.md](why.md): the problem, the research, how it compares
- [faq.md](faq.md) · [roadmap.md](roadmap.md)
