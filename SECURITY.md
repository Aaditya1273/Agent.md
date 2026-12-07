# Security policy

## Reporting a vulnerability

Email **contact@agentmd.tech** with "security" in the subject. Please include the version (`npx activate-agentmd --version`), what you ran, and what happened. Do not open a public issue for a vulnerability.

We confirm we received it, work on a fix with you, and credit you when it ships unless you would rather not be named.

## Scope

- The `activate-agentmd` CLI on npm.
- The runtime guard (`activate-agentmd-guard-*` packages on npm). Each binary's SHA-256 is pinned in the CLI and checked before it runs.
- The standards in this repository, when a standard tells an agent to do something unsafe.
- The Agent.md Autopilot GitHub App.

A way to make an agent do what its instruction files forbid, without the guard refusing it, is in scope. So is a false "all clear".
