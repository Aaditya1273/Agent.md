# Lock: what agents read and run, pinned and signed

## `agentmd.lock`

```bash
npx activate-agentmd lock            # write agentmd.lock; commit it
npx activate-agentmd lock --check    # in CI: fail on any change, an unpinned MCP server, or a release OSV lists as malicious
npx activate-agentmd lock --check --strict   # also fail npx/uvx servers that fetch dependencies at every start
```

`agentmd.lock` hashes every file an agent reads (instructions, rules, skills and their scripts, hook scripts, MCP and agent settings, `.vscode/tasks.json`) and pins the exact code each MCP server runs: package and exact version with registry integrity, a Docker digest, or a URL (query strings, which can carry tokens, are never written). Git-ignored files differ per machine and stay out, so a laptop and CI agree. Writing the lock asks npm and PyPI for integrity; `lock --check` asks OSV about pinned servers, and `--offline` skips both. Measured on 72 company repositories: 1,619 files and 35 MCP servers locked, 0 drift reported right after locking.

`lock --check` also reads the organisation's policy (`.agentmd/org.json` in the org's `.github` repository, see [enforce.md](enforce.md)): a banned MCP server or file fails the check whatever the lock says, and re-locking does not lift a ban. The runtime guard reads the same lock on every MCP tool call: a server whose configuration drifted from it is refused until a person re-locks.

## `integrity`, `sweep`, `sbom`

- **`integrity --install`**: a baseline of every file that configures the agent, kept outside the repository. A change made outside git (a hook planted in a gitignored `.claude/settings.local.json`, a server added to `.mcp.json`, a line appended to `CLAUDE.md`) is named before the next session reads it; `--restore` puts the files back.
- **`sweep`**: every locked dependency against OSV in one batch, including releases that turned malicious after you installed them.
- `sbom --out bom.json` writes CycloneDX 1.6 for the SBOM tools you already run. `cost` turns always-on tokens into dollars per developer per month and shows what `lint --fix` gives back; `cost --budget 1500` is a CI gate.

## Signed context bundles and receipts

```bash
npx activate-agentmd bundle keygen --out ~/keys/agentmd.key --kid acme-2026   # private key never inside the repo
npx activate-agentmd bundle sign --key ~/keys/agentmd.key                     # writes .agentmd/bundle.sig
npx activate-agentmd bundle verify                                            # exit 1 on any change
npx activate-agentmd bundle attest                                            # commit + context digest, as JSON
```

```
  ✗  the files an agent reads have changed since the bundle was signed
     modified    CLAUDE.md
     unapproved  .cursor/rules/new-rule.mdc
```

- Covers every instruction file plus installed standards, overrides and policy; per-developer `*.local.*` files stay out.
- `requireSignedContext: true` in `.agentmd/enterprise.json` makes `lint` fail on any unsigned change.
- **In CI, pin trusted keys from a secret** (`AGENTMD_BUNDLE_KEYS`), otherwise a pull request could swap the key in the repo and re-sign. `verify` warns when it isn't set.
- `attest` gives an auditor one record per build: the commit, a digest of every instruction in force, and whether it was approved.

**One receipt format.** A bundle signature, a runtime guard refusal and a Team evidence record are all the same thing: RFC 8785 JSON signed with Ed25519, the key named by its OpenSSH fingerprint and never carried. A receipt that brought its own key would prove only that somebody signed it, so `verify` looks the key up in a source you already trust:

```bash
npx activate-agentmd receipts key --signer github:<login>   # once per machine; add the line on GitHub as a signing key
npx activate-agentmd receipts <id> --json > receipt.json    # hand a refusal over
npx activate-agentmd verify receipt.json                    # anyone, anywhere: who signed it, and is it intact
```

The key is found in `AGENTMD_TRUSTED_KEYS` (a CI secret), else `.agentmd/signers.json` (committed through review), then the signer's GitHub SSH signing keys. `--offline` never asks GitHub; exit 1 if any receipt fails. The format: [docs/receipts.md](receipts.md).

Need a named reviewer's approval bound to the exact files your agents read, checked on every pull request? See [docs/team.md](team.md) and [agentmd.tech/pro](https://agentmd.tech/pro).

---

---

[← Docs](README.md)
