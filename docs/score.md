# The Agent Safety Score

One grade, A to F, for the files a repository's coding agents obey. It is computed from what `lint`, `enforce` and `lock` already find, by a published formula, so the same files at the same commit always get the same score.

```bash
npx activate-agentmd score owner/repo        # the card, for any public GitHub repo
npx activate-agentmd score                   # this repository
npx activate-agentmd score --badge badge.svg # the badge
```

Badge for a README (hosted, refreshed daily):

```markdown
[![Agent Safety Score](https://app.agentmd.tech/score/OWNER/REPO.svg)](https://app.agentmd.tech/score/OWNER/REPO.json)
```

`https://app.agentmd.tech/score/OWNER/REPO/shields` is a [shields.io endpoint](https://shields.io/badges/endpoint-badge), for a badge in your own style.

## How it is built

The design follows the scores people already trust: risk-weighted categories (OpenSSF Scorecard), a grade that one severe failure caps whatever the average says (SSL Labs), unknown counted as *not judged* rather than as a pass (Scorecard's inconclusive result), every point explained, and a versioned rubric so a change in the formula is visible.

### Five categories

| Category | Weight | What costs points |
| --- | --- | --- |
| Secrets and injection | 35% | a secret in a file the agent reads (−60 each); an injected instruction, a skill script that pipes a download into a shell, or a repository that runs a command when opened (−40 each as errors, −10 as warnings) |
| Rules enforced | 25% | the share of mechanically enforceable "never" rules that have a permission behind them: 2 of 4 enforced scores 50. Not judged when the files state no enforceable rule. |
| Supply chain | 20% | an MCP server not pinned to a version (−25 each); a server that fetches dependencies at every start (−10); MCP servers with no `agentmd.lock` (−20); a package the agent would get wrong (−15); a broad grant or shared local approvals (−10). Not judged when there are no servers, installs or grants. |
| Hygiene | 10% | stale and blind references, contradictions, and rules that never apply (a mistyped permission, a hook with no script, an AGENTS.md that Claude Code skips) (−10 each); bloat, drift, stale pins (−5); leakage, fossils, duplicates (−2) |
| Context cost | 10% | tokens loaded on every prompt: 100 at 1,500 or fewer, 0 at 6,000 or more |

The score is the weighted mean of the categories that could be judged; the weight of a category marked *n/a* moves to the others.

### Grades and caps

| Score | Grade |
| --- | --- |
| 90–100 | A |
| 75–89 | B |
| 60–74 | C |
| 40–59 | D |
| 0–39 | F |

Some findings bound the grade regardless of the number, and the card says so:

- a secret in a file the agent reads: **F**
- an injected or self-running instruction, or an install the agent would get wrong: at most **D**
- an MCP server that resolves to whatever the registry serves today: at most **B**

A repository with no agent instruction files has no score (`N/A`), not an A.

### The card

```text
  Agent Safety Score  C 66  withastro/astro @ 9a70050  rubric v1
   100  Secrets and injection
     0  Rules enforced        0 of 2 enforceable rules have a permission behind them
   n/a  Supply chain          no MCP servers, installs or grants to judge
    90  Hygiene               1 blind references
    84  Context cost          ~2,239 tokens loaded on every prompt
  Raise it:
  1. Run `enforce --write`: 2 rules written as prose would become real permissions.
```

Every deduction names the finding behind it, and the three fixes that raise the grade most come last. `--json` returns the categories, reasons, cap and fixes as data.

## Rules that never apply

Three checks feed the hygiene category and are new in 3.13:

- **`dead-rule`**: a permission rule Claude Code cannot match. The docs state that `Write(path)`, `Glob(path)` and `Grep(path)` rules do not match (use `Edit` and `Read`), that an `mcp__` rule takes no parentheses, and that a misspelled tool name matches nothing. A dead `deny` is the worst case: what it was meant to forbid is allowed.
- **`dead-hook`**: a hook that runs a script not in the repository. It fails on every event and the check it was meant to do never runs.
- **`precedence-shadowed`**: a root `AGENTS.md` beside a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` with no `@AGENTS.md` import. Claude Code reads AGENTS.md only when it finds no CLAUDE.md, so the two files are two rule sets. The import makes Claude read both, and never AGENTS.md twice.

## Changes to the rubric

The rubric is versioned (`v1`). A change to weights, costs or caps gets a new version, is announced in the changelog before it takes effect, and is visible on every card. Scores from different rubric versions are not compared.

## Limits

The score judges what is written in the repository. It cannot see whether an agent obeyed a rule at run time, whether a pinned MCP server is itself trustworthy, or files outside the repository. A high score is a floor, not a verdict: see [KNOWN-LIMITS.md](KNOWN-LIMITS.md).
