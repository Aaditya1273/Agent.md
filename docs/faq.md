# FAQ

**Is this a replacement for `CLAUDE.md` / `AGENTS.md` / Cursor rules?**
No. Those are file formats. Agent.md checks what's in them, keeps them true to your code, and turns the rules into controls.

**Isn't a linter a one-time fix?**
The files are read on every prompt and change on every PR. The runtime guard runs on every tool call, `pin` on every compaction, `guard` on every install, `ci` on every pull request, `learn` whenever you repeat yourself or the guard keeps refusing the same thing, `lint` whenever a dependency or path moves.

**Does it paste 30 standards into every prompt?**
No. Only version pins are always on. Standards load on demand, when the agent opens a matching file.

**Does `lint` need Agent.md installed in the repo?**
No. `npx activate-agentmd lint` works on any repository with any agent instruction files.

**What does the runtime guard do when the agent tries something irreversible?**
It pauses the call and tells the agent why; a person approves it with `agentmd allow` or it does not run. A call your `AGENTS.md` or `CLAUDE.md` forbids is refused, citing the line. Every refusal is signed, so anyone can check it later with `verify`.

**Will it slow my agent down?**
The runtime guard's hook takes 3.8–4.9 ms at p50 end to end (Linux x86_64, 12 CPUs), and the install gate about 39 ms; `pin` stays inside the token budget you give it.

**Does anything leave my machine?**
`init`, `install`, `link`, `pins`, `lint`, `pin`, `enforce`, `learn`, `memory`, `digest`, `cost`, `sbom`, `bundle`, `review --fast` and the runtime guard run locally. `lint --online` and `guard` ask npm, PyPI and OSV about package names only. `verify` asks GitHub for a signer's public signing keys unless `--offline`. `broker` asks AWS, GitHub, GCP or Azure for the short-lived token, and `learn --pr` pushes a branch to your own remote. `review` (model mode), `extract` and `test` send the diff or evidence to the Anthropic API under your own key. Anonymous usage counters are **off by default** and opt-in (`agentmd telemetry`).

**Does a pin actually change what a model writes?**
That is the right question, and it is being measured rather than assumed. Pins matter most when the model's training predates the version you run. Results are published once they repeat on a second model.

---

---

[← Docs](README.md)
