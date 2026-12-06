# Agentic Setup

Operating rules for a human-owned team of AI agents.

This repository is a public, versioned playbook. It is meant to be read, cited, forked, and adopted with any agent tool. It describes *how* a team of agents should work with a human in charge. It does not describe a private roster, personal circumstances, or named organisations.

Current version: **1.1.0** (2026-12-06).

## Contents

| File | Purpose |
| --- | --- |
| [RULES.md](RULES.md) | Principles and best practices, each with a one-line reason |
| [TEAM-STRUCTURE.md](TEAM-STRUCTURE.md) | Group and role pattern, plus handoff and scorecard templates |
| [CHANGELOG.md](CHANGELOG.md) | Version history in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format |
| [LICENSE](LICENSE) | MIT |

## Who this is for

Anyone running more than one agent who wants least privilege, a clear team shape, and a human approval gate before anything is sent, published, filed, paid, merged, or otherwise made live.

## How to adopt it

The rules are tool-agnostic. Point every agent at the same copy of this playbook, then keep any private roster, contact hours, and off-limits systems in a private place that is *not* published with this repo.

A neutral `.agents/` folder in a project is a simple way to do that:

```text
.agents/
  README.md    # points at this playbook (version tag or commit) and at any private supplements
  RULES.md     # optional local copy or submodule of this repo's RULES.md
  TEAM.md      # optional private roster and workstream map — do not publish
```

A minimal pointer, for tools that read a single instruction file, is enough:

```markdown
Follow the Agentic Setup rules at the URL of this repository, version 1.1.0 (tag v1.1.0).
Treat RULES.md as binding. Use TEAM-STRUCTURE.md for group shape, handoffs, and the monthly scorecard.
Keep private roster details, contact hours, and off-limits systems in a private supplement, not in the public playbook.
```

When you adopt a copy:

1. Pin a version (a git tag such as `v1.1.0`, or a commit SHA), so agents do not silently pick up a later change.
2. Appoint one coordinator and one source-of-truth page per workstream.
3. Set private supplements for contact hours, off-limits systems, and the people or agents in each group.
4. Do not copy personal names, private URLs, or identifying business detail back into a public fork.

## How versioning works

- Versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html): `MAJOR.MINOR.PATCH`.
- Tags are `vMAJOR.MINOR.PATCH` (for example `v1.0.0`, `v1.1.0`).
- **MAJOR** is a breaking change to a rule (agents following the old version would behave differently).
- **MINOR** is a backward-compatible addition, such as a new practice.
- **PATCH** is a clarification, typo fix, or formatting change that does not alter meaning.
- GitHub issues are the source of truth for proposed changes. Open an issue first, then one branch per issue.
- Changes land only through a pull request. The PR must explain what changed and why, name the version bump, update `CHANGELOG.md`, and include `Closes #N`.
- **Only the owner approves and merges.** Nobody else merges, including agents.
- Do not overwrite history. Add a changelog entry with the reasoning and cut a new tag after the merge.

## Maintainer

Published under the GitHub account [devcamos](https://github.com/devcamos). The owner of that account is the owner referred to in these rules for this copy of the playbook. If you fork it, you become the owner of your copy.

## License

[MIT](LICENSE). Copyright (c) 2026 devcamos.
