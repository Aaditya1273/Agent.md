# Roadmap

| Status | Item |
| --- | --- |
| ✅ **Shipping** | `init` (attach) · `demo` · runtime guard on Claude Code, Gemini CLI and Cursor (pauses irreversible calls, refuses what your files forbid, look-alike installs paused offline, signed refusals) · `memory` · one receipt format and `verify` · `broker` (AWS, GitHub App, GCP, Azure) · `digest` · `learn` from corrections and refusals, `learn --pr` · `enforce` for Claude Code and Codex · `lint` with 31 checks (+ SARIF, and in the browser at /inspect) · `audit` · `guard` · `pin` · `cost --budget` · `sbom` · version pins with 15 checks · signed context bundles · `lock` (agentmd.lock: what agents read and run, checked in CI) · `review --fast` · `test --baseline` · on-demand rules for 5 agents · MCP server · Agent Skills · 300+ standards · Motion category (Claude) |
| 🔬 **Measuring** | The effect of every pin (old-API rate with vs. without), on more than one model before anything is published · the runtime guard in a live Cursor session (Gemini CLI was verified live on 2 Nov 2026) · the broker on real GitHub App, GCP and Azure accounts, macOS and Windows |
| 🔨 **Next** | the runtime guard blocking on Codex · `pin` for Codex, Cursor and Gemini CLI · skill freshness against upstream releases · MCP capability scope · VS Code extension on the Marketplace · more Motion standards · library authors publishing their own pins |
| 💭 **Considering** | Signed-bundle format proposed to the AGENTS.md specification · a public scoreboard of agent-file health across popular repos |

---

---

[← Docs](README.md)
