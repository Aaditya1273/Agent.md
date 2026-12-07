# Data and network

What Agent.md reads, what it sends, and how to keep it offline. The CLI reads your repository on your machine; nothing is uploaded unless a row below says so.

## Local only

`init`, `install`, `link`, `pins`, `lint`, `pin`, `enforce`, `learn`, `memory`, `digest`, `cost`, `sbom`, `bundle`, `integrity`, `review --fast` and the runtime guard run locally and make no network calls.

## Network calls

| Command | Host | What is sent | Turn it off |
| --- | --- | --- | --- |
| `lint --online`, `guard` (install gate) | `registry.npmjs.org`, `pypi.org`, `api.npmjs.org`, `api.osv.dev` | package names and versions | leave out `--online`; the runtime guard's look-alike check is offline |
| `lock` | `registry.npmjs.org`, `pypi.org` | the name and exact version of each pinned MCP server, to record its integrity | `lock --offline` |
| `lock --check`, `sweep` | `api.osv.dev` | package names and exact versions | `--offline` |
| `audit owner/repo` | `api.github.com`, `raw.githubusercontent.com` | the public repository name | run `lint` on a clone instead |
| `install`, `init --presets` | `raw.githubusercontent.com` | the standard's path in this repository | do not install standards |
| `verify` | `api.github.com` | the signer's GitHub login, to read their public SSH signing keys | `--offline` |
| `broker` | AWS, GitHub, GCP or Azure | a request for a short-lived token, under your own credentials | do not use `broker` |
| `learn --pr` | your own git remote | a branch with the proposed rules | `learn --write` locally |
| `notify` | the webhook you set | the kind of refused action and the reason, never its arguments | `notify --off` |
| `review` (model mode), `extract`, `test` | `api.anthropic.com` | the diff or evidence, under your own API key | `review --fast` |
| `telemetry` | `agentmd.tech` | nine fields: command, success, duration bucket, versions. No path, repository, package, diff or finding | **off by default**; opt in with `agentmd telemetry --enable` |

The MCP server (`agentmd.pages.dev/api/mcp`) and the GitHub App are services you connect yourself; neither is used by the CLI unless you add it.

## The runtime guard binary

`init` installs `agentmd-guard` from the npm package for your platform and checks its SHA-256 against the hash pinned in the CLI before it runs. The guard makes no network calls of its own; the optional shared memory service is reached only when you set `AGENTMD_MEMORY_URL`.

---

[← Docs](README.md)
