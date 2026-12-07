# Getting started

Every step works on any repository; nothing to install first.

**1. Check every file your agent reads**: works on any repository, nothing to install first

```bash
npx activate-agentmd lint
```

```
  ERROR   CLAUDE.md:14  secret
          Looks like an Anthropic API key. Instruction files are sent to the model on every session — rotate it, then read it from the environment.
  ERROR   .cursor/rules/deploy.mdc:3  injection
          An HTML comment carries an instruction. GitHub hides comments from reviewers but the agent reads them.
  WARNING CLAUDE.md:1  stale-pins
          The version pins in the agentmd block do not match the dependencies this project now runs.

  2 errors, 1 warning across 6 instruction files
```

**2. Attach the runtime guard, and gate every install the agent runs**

```bash
npx activate-agentmd init               # runtime guard on Claude Code, Gemini CLI and Cursor; "never" lines compiled
npx activate-agentmd guard --install    # the install gate, online checks included
npx activate-agentmd demo               # two minutes, offline: see it pause and refuse
```

<div align="center">
<img src="../assets/guard.gif" alt="agentmd guard blocking a typosquat, an untrusted registry and a hidden index directive, passing a clean install, and installing itself as a Claude Code hook" width="92%">
</div>

**3. Keep the rules, and make "never" real**

```bash
npx activate-agentmd pin --install      # hard rules from nested and path-scoped files survive /compact
npx activate-agentmd enforce --write    # "never" lines become permissions.deny
```

```text
  Enforcement  6 hard rules · 5 prohibitions · 4 enforceable · 0 enforced · 2 left to the model

  ! prose only CLAUDE.md:3  Never force-push.
               force pushes: Bash(git push --force:*), Bash(git push -f:*), Bash(git push --force-with-lease:*)
  ! prose only CLAUDE.md:4  Never edit `.env`.
               edits to `.env`: Edit(./.env)

  ! 9 deny rules would make the prose above enforced. `agentmd enforce --write` adds them to .claude/settings.json.
```

**4. See what your context costs, and what it loads**

```bash
npx activate-agentmd cost
npx activate-agentmd sbom --out bom.json
```

<div align="center">
<img src="../assets/sbom.gif" alt="agentmd sbom listing every component an agent loads with a context digest, then agentmd cost pricing the always-on context per developer per month" width="92%">
</div>

**5. Detect the stack, pin breaking changes, install standards**

```bash
npx activate-agentmd init --presets
npx activate-agentmd link
```

```
  ✓ Next.js                  package.json (next)
  ✓ PostgreSQL               package.json (pg)
  ⇅ Next.js 16               node_modules (next 16.0.3)    (version pin)
  ⇅ Prisma 7                 package.json (@prisma/client ^7.0.0)

Recommended packages for claude:
  Security       authentication, owasp, sql-injection
  Database       postgres, prisma, indexes, migration
Install these? [Y/n]
```

`link` writes a managed block into whichever of `CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, `GEMINI.md` and `copilot-instructions.md` your tools read. Commit `.agentmd/` and the whole team gets the same rules.

<div align="center">
<img src="../assets/quickstart.gif" alt="agentmd init detects the stack, pins the majors you run and installs matching standards; link writes them into every agent file" width="92%">
</div>

**6. Check a diff: deterministic, offline, zero tokens**

```bash
npx activate-agentmd review --fast --fail-on=high
```

<div align="center">
<img src="../assets/demo.gif" alt="A commit that builds SQL by string interpolation; agentmd review --fast catches it offline and fails the check" width="92%">
</div>

**Or try it in the browser in 10 seconds** at **[agentmd.tech/inspect](https://agentmd.tech/inspect)**: drop a `package.json` to see every major your agent will get wrong, or paste a `CLAUDE.md` to check it. Nothing is uploaded.

<a href="https://agentmd.tech/connect"><img src="https://raw.githubusercontent.com/Aaditya1273/Agent.md/main/assets/setup.png" alt="Set up in one command — Claude Code, Cursor, Codex, Gemini CLI, VS Code, Antigravity" width="100%"></a>

---

---

[← Docs](README.md)
