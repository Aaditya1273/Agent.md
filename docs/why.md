# Why Agent.md

The problem, the loop Agent.md runs on, what the research says, and how it compares.

## The problem

Every coding agent reads a rules file first, on every prompt, and trusts it more than your code. Nobody reviews those files like code, and nothing enforces what they say.

### 1. They go stale, and the agent follows the stale file

In 320 runs across 40 projects, **90.1% of agent choices followed an outdated instruction file over the existing code**. Claude Code noticed the conflict in 79 of 80 runs and followed the file anyway. One sentence telling the agent to prefer the code raised code-following from 4.2% to 91.4% ([arXiv 2610.30571](https://arxiv.org/abs/2610.30571)).

### 2. The rules vanish, and "never" is only a sentence

- After a session compacts, violations of the project's own rules go **from 0% to 30–59%** ([arXiv 2606.22528](https://arxiv.org/abs/2606.22528)). Claude Code now re-reads the root `CLAUDE.md` after `/compact`; nested files and path-scoped rules come back only on demand ([Claude Code docs](https://code.claude.com/docs/en/memory)).
- In 481 public `CLAUDE.md` files, only **4.4–16% of security rules have a control that enforces them** ([arXiv 2608.23550](https://arxiv.org/abs/2608.23550)). "Never force-push" is advice until something refuses the command.

### 3. They are an unguarded attack surface

- **~0.7% of public agent instruction files contain a live credential**, mostly pasted by hand ([Radware, Aug 2026](https://www.radware.com/blog/the-new-env-measuring-credential-leakage-in-ai-agent-instruction-files/)), and mainstream secret scanners don't watch these files.
- **Shared rule files make agents install look-alike packages** with 79% success across 8 agents and 13 models ([arXiv 2610.09264](https://arxiv.org/abs/2610.09264)); editing only a README or requirements file makes agents pull from attacker indexes ([authors at Microsoft, arXiv 2607.15143](https://arxiv.org/abs/2607.15143)).
- **Rule files are a working prompt-injection channel** ([Aletheia, 2026](https://arxiv.org/abs/2609.39678)); skill scanners stop at `SKILL.md`, and Trail of Bits bypassed every one it tested ([CSA / Trail of Bits](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-agent-skill-scanner-bypass-20260610-csa/)).

### 4. They bloat, and bloat costs accuracy

- Agent instruction files **grow +226% over their lifetime**, and noisy instructions **cut instruction-following by 24 points** ([arXiv 2608.11095](https://arxiv.org/abs/2608.11095)).
- **91 of the 100 most-starred repos** have at least one configuration smell: leaked lint rules, bloat, dead references, contradictions, never-edited `/init` output ([arXiv 2606.15828](https://arxiv.org/abs/2606.15828)).

> **The fix:** check every file the agent reads like you check code, keep the rules in context, turn the "never" lines into controls, and gate the installs. Every time, not once.

---

## Every time, not once

A linter you run once is a one-time fix. These files are read on every prompt, so Agent.md sits on the moments they fail:

```mermaid
flowchart LR
    S([Session start / compaction]) -- pin re-injects the hard rules --> A[Your agent]
    T([Every tool call]) -- the runtime guard pauses irreversible calls and refuses forbidden ones --> A
    I([Every install the agent runs]) -- guard blocks look-alikes and bad indexes --> A
    N(["Every 'never' line"]) -- enforce compiles it to a deny rule --> A
    C([Every correction you repeat]) -- learn proposes it as a rule --> F[(CLAUDE.md · AGENTS.md · rules · skills)]
    F -- read on every prompt --> A
    P([Every pull request]) -- lint · enforce --check · cost --budget --> F
    R([Every dependency bump]) -- stale pins · drift · dead paths --> F
```

| Moment | Command | What happens |
| --- | --- | --- |
| Session start, `/compact`, resume | `pin --install` | Claude Code re-reads the root `CLAUDE.md` itself; `pin` brings back the hard rules from nested files and path-scoped rules, which return only on demand |
| The agent runs `git push --force`, drops a database, deletes a volume | `init` | the runtime guard pauses it for a person and signs the refusal; with `memory on`, the third try is blocked |
| The agent runs `pip install` / `npm install` | `guard --install` | look-alikes, untrusted indexes and vulnerable pins are blocked, with the reason |
| You write "never …" | `enforce --write` | it becomes a deny rule the harness applies |
| You correct the agent twice, or the guard refuses the same call three times | `learn` | it is proposed as a rule; `--pr` opens it for review |
| Every Monday | `digest` | what the guard stopped and what was learned, in one message |
| Something edits the agent's config outside git | `integrity --install` | the next session is told what changed, before it reads it; `--restore` puts it back |
| A comment reaches an agent action in CI | `screen --github` | text with the shape of an injection stops the job before the agent reads it |
| A locked version turns out to be malicious | `sweep` | the run fails and names the release |
| The guard stops an agent | `notify --set` | the refusal is posted to your channel as it happens |
| A pull request touches the files | `ci --write` | lint, enforce coverage and a token budget, in one workflow |
| A dependency or a path changes | `lint` | stale pins, drift and dead references fail the check |

## What the research says, and what we built

| Finding | What Agent.md does |
| --- | --- |
| 90.1% of agent choices followed a stale instruction file over the code; one precedence sentence fixed most of it ([arXiv 2610.30571](https://arxiv.org/abs/2610.30571)) | `code-drift` flags a file that disagrees with `.editorconfig` or the test runner you install; `lint --fix` adds the precedence sentence |
| Rule violations rise from 0% to 30–59% after compaction ([arXiv 2606.22528](https://arxiv.org/abs/2606.22528)) | Claude Code now re-reads the root `CLAUDE.md` after `/compact` ([docs](https://code.claude.com/docs/en/memory)); `pin --install` re-injects the hard rules from nested files and path-scoped rules, which come back only on demand |
| Only 4.4–16% of security rules in instruction files have an enforcing control ([arXiv 2608.23550](https://arxiv.org/abs/2608.23550)) | `enforce` compiles "never" lines into deny rules and shows the coverage |
| Turning repeated corrections into rules, kept only when they measurably help, is where the gain comes from ([arXiv 2610.14216](https://arxiv.org/abs/2610.14216)) | `learn` proposes rules from the corrections you repeat; you decide what stays |
| Generic always-on context files give no gain in task success at 20%+ more cost; repository overviews don't help ([ETH, arXiv 2602.11988](https://arxiv.org/abs/2602.11988)) | **Only version pins are always on.** Standards load on demand; `redundant-overview` flags sections copied from the README |
| Version-specific API facts help; naming the version alone doesn't ([LibEvoBench](https://arxiv.org/abs/2606.25402)) | Pins state the *changed API*, read from what is actually installed |
| Compliance dilutes as instructions pile up; curators append and never delete ([arXiv 2610.11007](https://arxiv.org/abs/2610.11007)) | `accretion` flags files that only ever grew; `cost --budget` caps always-on tokens in CI |
| Shared rule files carry **package hallucination attacks** with 79% success; detectors miss most or cry wolf ([arXiv 2610.09264](https://arxiv.org/abs/2610.09264)) | `package-swap` is deterministic; `--online` asks npm and PyPI whether a name exists |
| A deterministic pre-install hook closes 10 of 11 install-time attack scenarios ([authors at Microsoft, arXiv 2607.15143](https://arxiv.org/abs/2607.15143)) | `guard` is that hook, plus `install-source` in lint so the poisoned line is caught at review time too |
| 15.4% of 2,660 public agent setups (in 3,171 repos) carry an unpinned MCP package or a broad execution grant ([Red Hat, arXiv 2609.07360](https://arxiv.org/abs/2609.07360)) | `mcp-unpinned`, `permissions`, `skill-preapproval`; `sbom` lists every server and grant with its pin state |
| 57% of contradictions flagged by an LLM judge were real; the rest were noise ([arXiv 2606.15828](https://arxiv.org/abs/2606.15828)) | `conflict` only fires on exact opposite-polarity pairs and lockfile mismatches |
| Skills spread by copying with no version or provenance ([arXiv 2610.11169](https://arxiv.org/abs/2610.11169)) | `sbom` hashes every skill and script so a copy can be matched to its source; `skill-conflict` catches duplicates |

---

## How it compares

| | Agent.md | Hand-written `CLAUDE.md` | Skills marketplaces | Docs retrieval (Context7) | Code review bots |
| --- | :--: | :--: | :--: | :--: | :--: |
| Lints `CLAUDE.md` / `AGENTS.md` / rules / skills for secrets, injection and drift | ✅ 31 checks | ❌ | ⚠️ `SKILL.md` only | ❌ | ❌ |
| Rules from nested and path-scoped files survive compaction | ✅ `pin` | ❌ | ❌ | ❌ | ❌ |
| "Never" lines become enforced controls | ✅ `enforce` | ❌ | ❌ | ❌ | ❌ |
| Gates the agent's own installs | ✅ `guard` | ❌ | ❌ | ❌ | ❌ |
| Breaking changes for *your* installed majors, in context before the agent writes | ✅ | ✋ by hand | ❌ | ⚠️ when the agent asks | ❌ |
| Signed, approved context with an audit record per commit | ✅ | ❌ | ❌ | ❌ | ❌ |
| Works across Claude Code, Cursor, Codex, Gemini CLI, Copilot | ✅ 5 | ❌ 1 | ⚠️ varies | ✅ via MCP | ⚠️ varies |
| Runs offline, no account, no API key for the core | ✅ | ✅ | ⚠️ | ❌ | ❌ |
| Open source | ✅ MIT (the CLI; the runtime guard binary is proprietary) | n/a | ⚠️ varies | ⚠️ partly | ❌ mostly |

**Built to be trusted:**

1. **Neutral across vendors.** One tool for the files every agent reads, signed with *your* key, not any vendor's.
2. **Deterministic, not model-judged.** Every rule has a must-catch and a must-not-fire sample, tested in CI, and every new rule is diffed on real repositories before it ships. A gate that cries wolf gets switched off.
3. **Evidence-first.** A check, a pin or a standard ships when it is measured, not when it sounds right.

---

---

[← Docs](README.md)
