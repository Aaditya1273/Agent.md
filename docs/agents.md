# Supported agents

| Target | File written | Read by |
| --- | --- | --- |
| `claude` | `CLAUDE.md` + `.claude/rules/` | Claude Code |
| `agents` | `AGENTS.md` | Codex, Amp, Jules, Antigravity, Devin and others |
| `cursor` | `.cursor/rules/agentmd.mdc` + one scoped rule per standard | Cursor |
| `gemini` | `GEMINI.md` | Gemini CLI |
| `copilot` | `.github/copilot-instructions.md` + `.github/instructions/` | GitHub Copilot |

**Runtime guard.**

| Agent | How it is guarded |
| --- | --- |
| Claude Code | blocks, through the `PreToolUse` hook `init` attaches |
| Gemini CLI | blocks, through the `BeforeTool` hook `init` attaches (project settings load in a trusted folder) |
| Cursor | blocks, through the `preToolUse` hook `init` attaches; editor and `cursor-agent` |
| Codex | advisory MCP check (`agentmd-guard init mcp`), not attached by `init`; Codex's own rules carry the "never" lines |

The Gemini CLI hook was verified in a live session (gemini-cli 0.66.0, 2 Nov 2026: force-push and a repo never-line blocked, `git status` allowed); the Cursor hook is checked against Cursor's documented payload, not yet in a live session.

---

[← Docs](README.md)
