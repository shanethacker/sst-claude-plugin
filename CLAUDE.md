# sst Plugin

Personal Claude Code toolkit. Namespace: `sst`.

## What's in This Plugin

| Component | Type | Purpose |
|---|---|---|
| `sst:review-dependabot-prs` | Skill | Reviews open Dependabot PRs — compatibility, breaking changes, CI status |
| `sst:pr-check` | Skill | Runs quality gates (lint, format, type check, tests) before a PR |
| `sst:gen-test` | Skill | Generates tests following the project's established conventions |
| `sst:update-runbooks` | Skill | Audits operational runbooks for drift against the current codebase |
| `sst:explain-code` | Skill | Explains code with analogies, ASCII diagrams, and step-by-step walkthroughs |
| `sst:explain-pr` | Skill | Produces a narrative document explaining all changes in a PR or branch |
| `sst:make-presentation` | Skill | Builds research-backed technical presentation content (markdown, optional PPTX) |
| `code-reviewer` | Agent | Reviews code changes for correctness, conventions, and coverage |
| `security-reviewer` | Agent | Reviews code changes for security vulnerabilities |
| `presentation-reviewer` | Agent | Reviews presentation drafts for structure, clarity, and accessibility |

## Design Principles

**Generalized, not generic.** Skills in this plugin were developed against a specific
Django/Python project and then generalized. They discover project conventions
at runtime rather than assuming a particular stack. Project-specific overrides belong
in the project's own `.claude/` directory.

**Procedural skills use `disable-model-invocation: true`.** The skills that orchestrate
workflows (`review-dependabot-prs`, `pr-check`, `update-runbooks`, `make-presentation`) set
this flag; `gen-test`, `explain-code`, and `explain-pr` do not because they write output
directly.

**Runtime-neutral, not harness-specific.** Skills in this plugin name tools by role (the
session's subagent tool, web search) rather than by one harness's tool or model names.
Commands are written for the shell the session provides. Where a command depends on the
operating system or shell, a skill states the intent and the platform differences and
gives one example, so that it runs on any agent runtime.

## Adding New Components

Follow the conventions in the parent directory's `CLAUDE.md` (`../CLAUDE.md`).

When generalizing a project-specific skill:
1. Replace hardcoded tool names, paths, and framework versions with discovery steps
2. Move project-specific content to the project's `.claude/` directory
3. Keep only the workflow pattern in the plugin skill

## Prerequisites

- [`gh`](https://cli.github.com/) — required by `review-dependabot-prs`, `pr-check`, and `update-runbooks`
- `deep-research` — used by `make-presentation`'s research phase. It's a bundled Claude Code
  workflow (not a plugin), so it ships by default and needs no separate install. Falls back to
  scoped web search per claim if bundled skills/workflows are disabled (`disableBundledSkills`).
- [`pandoc`](https://pandoc.org/) — optional, only for `make-presentation`'s PowerPoint export
