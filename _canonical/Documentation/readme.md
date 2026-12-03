---
name: readme
category: Documentation
description: README writing rules — prevent models from placing feature lists and decorative badges before runnable setup, inventing commands, and duplicating documentation.
license: MIT
author: Agent.md maintainers
last-verified: 2026-12-03
reviewed-by: dkprajapat1
version: 2.0.0
---
# Purpose

Rules for writing project and package READMEs. Explain what the project
does, why it is useful, and how to start using it. Prioritise first use
over promotional content and implementation details.

→ [GitHub — About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

---
# Describe the project, not the stack

```markdown
<!-- Wrong: lists technologies and makes unsupported claims without explaining the project's purpose -->
# Task Manager
A modern, production-ready application built with Node.js and MongoDB.

<!-- Right -->
# Task Manager
A REST API for creating, assigning, and tracking tasks across small teams.
```

Start with the project name and a concise description of its purpose.
Mention the stack when it helps readers evaluate or use the project.
State relevant project status and limitations. Do not invent capabilities
or make unsupported quality claims.

→ [Google — READMEs](https://google.github.io/styleguide/docguide/READMEs.html)

---
# Put the quick start first

Use this default order, omitting sections that do not apply:

| Section | Content |
| --- | --- |
| Title and description | Purpose and intended users |
| Quick start | Prerequisites, setup, first use |
| Configuration | Supported settings and defaults |
| Usage | Representative examples |
| Documentation | Links to detailed guides |
| Support and contributing | Help and contribution instructions |
| Licence | Actual licence, if present |

Include essential configuration in the quick start before execution.
For a library, show a minimal API call; for a CLI, a useful command;
for an application, how to start and access it.

Do not place exhaustive feature lists or architecture diagrams before
runnable setup instructions. Keep the first command near the top.

→ [Google — Organizing documents](https://developers.google.com/tech-writing/two/large-docs)

---
# Keep only useful badges

```markdown
<!-- Wrong: decorative badges obscure the project description and delay setup -->
# Task Manager
![Fast](badge-url)
![Awesome](badge-url)

<!-- Right: useful description without decorative badges -->
# Task Manager
A REST API for tracking team tasks.
```

Keep only accurate badges that help readers, such as build status,
published version, or licence. Omit badges without verified destinations
or values. The example badge paths above are illustrative, not real links.

→ [Agent.md — Issue #28](https://github.com/Aaditya1273/Agent.md/issues/28)

---
# Commands must be runnable, not plausible

Inspect manifests, lockfiles, scripts, and entry points before writing
commands. This example assumes a Node.js 22 application with a matching
npm lockfile, a `dev` script serving port 3000, and no required
external configuration.

````markdown
<!-- Wrong: vague instructions leave readers without runnable setup commands -->
Install the dependencies and start the server.

<!-- Right -->
## Quick start
Requires Node.js 22 and npm. From the repository root:

```bash
npm ci
npm run dev
```

Open http://localhost:3000.
````

- Use the package manager and scripts supported by the project.
- Use `npm ci` with an existing matching npm lockfile and required npm flags.
- State prerequisites, working directory, and expected results.
- Keep shell prompts and output outside copyable commands.
- Label platform-specific syntax and explain placeholders.

Never invent commands, versions, ports, endpoints, or repository URLs.
Ask for missing information or mark it as unknown. Test setup when possible;
disclose when instructions have not been executed.

→ [npm — npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/),
[npm — npm run](https://docs.npmjs.com/cli/v11/commands/npm-run/),
[Google — Command-line syntax](https://developers.google.com/style/code-syntax)

---
# Configure before execution

```markdown
<!-- Wrong: starting before required configuration can cause startup errors -->
Run `npm run dev`. Configure the database if startup fails.

<!-- Right: assumes these settings and files exist -->
Create `.env` from `.env.example` before starting the application.

| Variable | Required | Description |
| --- | --- | --- |
| DATABASE_URL | Yes | Database connection string |
| PORT | No | HTTP port; defaults to 3000 |

Set `DATABASE_URL` to the connection string of your local database.
```

Document only supported variables, files, and defaults. Explain how to
obtain required values. Use descriptive placeholders, never real secrets
or weak credentials presented as usable configuration.

→ [Google — Procedures](https://developers.google.com/style/procedures),
[Google — Placeholders](https://developers.google.com/style/placeholders),
[GitHub — Sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

---
# Show usage, not just installation

````markdown
<!-- Wrong: describes functionality without showing how to exercise it -->
The API supports task management.

<!-- Right: assumes a local unauthenticated POST /tasks endpoint -->
## Create a task
With the server running, use Bash with curl installed:

```bash
curl -i -H 'Content-Type: application/json' \
  -d '{"title":"Write documentation"}' http://localhost:3000/tasks
```

Expected HTTP status: `201`.
````

Show a minimal operation exercising primary functionality. Use actual
API signatures, request formats, and authentication requirements.
Distinguish expected results from observed test results.

→ [Google — READMEs](https://google.github.io/styleguide/docguide/READMEs.html),
[curl — Manual](https://curl.se/docs/manpage.html)

---
# Link to details, do not duplicate them

Keep orientation, setup, and basic usage in the README. Link to existing
API references, architecture and deployment guides, `CONTRIBUTING.md`,
`CHANGELOG.md`, and `LICENSE` as appropriate.

```markdown
<!-- Wrong: hardcoded repository and branch may point to the wrong revision in a fork or another branch -->
[API reference](https://github.com/owner/project/blob/main/docs/api.md)

<!-- Right: relative to the root README when rendered on GitHub -->
[API reference](docs/api.md)
```

Use relative links for repository-local files in GitHub project READMEs.

For npm package READMEs, rely on relative links only when `package.json`
has valid repository metadata, including `repository.directory` for
packages in subdirectories where applicable. Otherwise, use verified
absolute URLs to the intended repository files.

Verify links in their intended rendering environment. Do not invent
documentation paths or create empty sections. Small projects may keep
all necessary documentation in the README.

→ [GitHub — Relative links](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes#relative-links-and-image-paths-in-markdown-files),
[npm — README relative link resolution](https://github.com/npm/feedback/discussions/210)

---
# Anti-patterns
| Anti-pattern | Why it fails | Fix |
| --- | --- | --- |
| Stack-first description or unsupported claims | Obscures purpose or misleads readers | State verified purpose and status |
| Feature list before quick start | Delays first use | Move runnable commands earlier |
| Wall of badges | Obscures essential information | Keep useful, accurate badges |
| Invented commands or wrong package manager | Setup fails | Inspect project files |
| Missing prerequisites or working directory | Commands fail or target wrong files | State requirements first |
| Configuration after startup | Causes avoidable errors | Configure before execution |
| Credentials in examples | Exposes secrets | Use explained placeholders |
| Installation without usage | No example of primary functionality | Show a useful operation |
| Fabricated test results | Misrepresents verification | Separate expected and observed results |
| Duplicated docs or invalid links | Content drifts or becomes inaccessible | Link to verified authoritative files |

---
# Checklist
- [ ] Purpose, project status, and capability claims are accurate
- [ ] Quick start precedes secondary details; badges are useful and verified
- [ ] Commands match supported scripts, package manager, and lockfile
- [ ] Prerequisites, working directory, shell, and placeholders are clear
- [ ] Required configuration precedes execution; defaults are accurate
- [ ] No real credentials or weak example secrets are included
- [ ] A minimal example demonstrates primary functionality
- [ ] Expected results are separate from observed results
- [ ] Setup is tested or untested status is disclosed
- [ ] Links resolve in their intended rendering environment; detailed docs are not duplicated
- [ ] Support, contribution, and licence information match the project