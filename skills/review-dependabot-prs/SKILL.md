---
name: review-dependabot-prs
description: >
  This skill should be used when the user mentions "dependabot", "dependency updates",
  "review dependency PRs", "check dependabot PRs", or asks about open PRs from Dependabot.
  Reviews open Dependabot pull requests for compatibility, urgency, breaking changes, and
  CI/CD status, producing a structured recommendation report. Default reviews all open
  Dependabot PRs; accepts specific PR numbers as arguments.
disable-model-invocation: true
---

# Review Dependabot PRs

Analyze Dependabot PRs and produce an evidence-based recommendation report. Do NOT merge or close PRs — only report.

## Arguments

- No args: review all open Dependabot PRs
- PR numbers (e.g., `1755 1754`): review only those PRs

## Workflow

### Phase 1 — Discover PRs

```bash
# All open dependabot PRs (default)
gh pr list --author "app/dependabot" --state open --json number,title,headRefName,labels,createdAt,url

# Or fetch specific PRs
gh pr view <number> --json number,title,headRefName,labels,createdAt,url,body,statusCheckRollup,author
```

If no open Dependabot PRs exist, report that and stop.

A PR is **grouped** when it updates more than one package. Dependabot titles these `Bump the <group> group ... with <N> updates`.

### Phase 2 — Parallel research (use subagents)

Launch one subagent per PR, using the session's subagent tool (all in parallel). Each subagent receives the full context below and investigates a single PR. For a grouped PR, also pass the absolute path of `references/grouped-prs.md` and tell the subagent to follow it alongside these instructions.

#### Per-PR subagent instructions

For each PR, the subagent must gather and return ALL of the following:

**A. PR & diff details**
- `gh pr view <number> --json body,files,commits,statusCheckRollup,author,headRefOid`
- `gh pr diff <number>` — read the actual diff to see what changed
- Identify: package name, old version, new version, ecosystem and directory

**B. Lockfile check**
- If the diff modifies a dependency manifest (`pyproject.toml`, `package.json`, `Cargo.toml`, etc.), check whether the corresponding lockfile was also updated in the same PR
- Examine the repo to determine which lockfile format is in use (`requirements.txt`, `uv.lock`, `poetry.lock`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, etc.)
- If the lockfile was NOT updated, flag this — the consumer may need to regenerate it before merging

**C. CI/CD status** (critical — do not skip)
- From `statusCheckRollup`, report each check's name, status, and conclusion
- If any checks are still running, say so — do not speculate on outcome
- If checks failed, fetch failure logs: `gh run view <run-id> --log-failed` and summarize

**D. Local checks in a temp copy** (PRs authored by `app/dependabot` only)

CI is the first source of evidence. Run a local check only where CI gives no answer:
- **Resolve**: CI never completed dependency resolution, or the PR is grouped and resolution failed (the grouped-PR reference adds the hold-back search).
- **Lint**: the PR bumps a linter or formatter that CI runs, and CI's lint or format-check step never ran.

If neither applies, skip this section and say so in the report. Otherwise:

1. Record the user's checkout state: `git status --short` and `git branch --show-current`.
2. Clone the PR head into a fresh temp directory, outside any checkout. Use the temp directory the session names; when it names none, use the operating system's temp directory. Record its path (called `$tmp` below) and write that path literally in every later command, because a variable set in one command may not carry over to the next. Example in bash:
   ```bash
   tmp="$(mktemp -d "${TMPDIR:-/tmp}/review-dependabot.XXXXXX")"
   gh repo clone <owner>/<repo> "$tmp/repo" -- --depth 1 --branch <headRefName>
   git -C "$tmp/repo" rev-parse HEAD   # must equal the PR's headRefOid
   ```
   The examples in this step are bash. Write the commands for the shell the session provides, which may differ in how it creates a temp directory, sets a variable, or runs a program given as a quoted path (PowerShell needs the call operator `&`). Run the clone from the temp directory, because the clone is what creates `repo`.
   Every command after the clone runs with `$tmp/repo` as its working directory. Install each missing tool with a command that names its destination under `$tmp`, and run it by its full path there. Example in bash for a Python tool:
   ```bash
   python3 -m venv "$tmp/venv-<tool>-<version>"
   "$tmp/venv-<tool>-<version>/bin/python" -m pip install --no-cache-dir "<tool>==<version>"
   "$tmp/venv-<tool>-<version>/bin/<tool>" --version
   ```
   Two details differ by platform: the Python launcher is `python3` or `python`, whichever the session provides, and a virtual environment keeps its executables in `bin/` on Unix and in `Scripts\` on Windows.
   For other ecosystems, name the destination the same way (for example `npm install --prefix "$tmp/node-<tool>" <tool>@<version>`). If a tool cannot be installed under `$tmp`, record that check as skipped.
3. **Resolve**: find the project's lock command (task runner, Makefile, CI config) and run it. Then compare it with CI's install step: if CI installs anything the lock command does not resolve (dependency groups, extras, other requirement files), resolve each of those too, using a resolve-only form of CI's install command with the same inputs and constraints (a dry run, or output written under `$tmp`). Record each command, its exit code, and each conflict it reports.
4. **Lint**: run the project's lint command and format-check command in check-only mode (drop autofix flags such as `--fix`; run the formatter in its check mode, such as `--check`), each once with the PR's version of the tool and once with the base branch's version, on the same tree. Errors or reformats only the new version reports are caused by the bump.
5. Done when every check above has a recorded command and result, every tool you installed runs from a path under `$tmp`, and the user's checkout matches step 1. Report the temp directory path.

**E. Dependency research** (use the session's web search and web fetch tools for current info, and a documentation MCP server such as Context7 when one is connected)
- Search for the package's changelog / release notes between old and new version
- Identify: bug fixes, new features, deprecations, **breaking changes**
- Check for CVEs or security advisories fixed in this range
- Check if the new version is the latest stable release or a pre-release
- Note any runtime or framework compatibility requirements

**F. Cross-dependency compatibility**
- Read the project's dependency manifest to find other packages that interact with this one
- Flag any version constraints that might conflict
- Check if other pinned packages have known incompatibilities with the new version

**G. Codebase impact scan**
- Search the codebase for imports of the package and usage of any APIs marked as changed/deprecated in the changelog
- If breaking changes exist, estimate the scope of code changes needed (files, lines, complexity)

**H. Confidence and evidence**
- Label each statement as one of: **Confirmed** (verified from docs/changelog), **Likely** (strong indirect evidence), or **Speculative** (reasonable inference, not verified)

### Phase 3 — Cross-PR compatibility analysis

After all subagents return, analyze **interactions between PRs**:
- Do any PRs update packages that depend on each other?
- Could merging one PR affect the viability of another?
- Is there a recommended merge order?
- Are there groups that should be merged together or kept separate?

### Phase 4 — Generate report

Produce a single structured report. Use this format for each single-package PR; a grouped PR uses the format in `references/grouped-prs.md`:

```
## PR #<number>: <title>
**Package**: <name> | **From**: <old> | **To**: <new> | **Ecosystem**: <dir>

### Lockfile sync
⚠️ **Lockfile not updated** — manifest changed but lockfile was not updated in this PR
(or: ⚠️ Lockfile updated but does not resolve — <conflict> / ✅ Lockfile updated in PR / N/A — no manifest change)

### CI/CD Status
<status of each check — pass/fail/running>

### Local checks
<each check run in the temp copy: command, exit code, result — or "Not needed: CI covered resolution, lint and format-check">

### What changed (old → new)
- <key changes grouped: security fixes, bug fixes, features, breaking changes>

### Security
- <CVEs fixed, severity, whether the vulnerability affects this project's usage>
- If none: "No known security advisories in this version range"

### Compatibility
- Runtime: <compatible? evidence>
- Framework: <compatible? evidence>
- Cross-dependencies: <any conflicts with other pinned packages>

### Codebase impact
- <imports/usage found, any API changes affecting the codebase>
- Effort estimate: None / Low / Medium / High (with explanation)

### Recommendation
**Action**: Merge / Merge with caution / Hold / Close
**Urgency**: Critical (security) / High / Normal / Low
**Reasoning**: <1-3 sentences>
**Confidence**: <Confirmed / Likely / Speculative — and why>
```

After all individual PR sections, add:

```
## Cross-PR Analysis
- <dependency interactions between PRs>
- <recommended merge order, if any>
- <groups that should be merged together>

## Summary Table
| PR | Package | Action | Urgency | CI | Lockfile | Effort | Confidence |
|----|---------|--------|---------|----|----------|--------|------------|

## Manual testing suggestions
<If any PR warrants manual testing, describe what to look for>
```

## Important rules

- **Thoroughness over speed**: Research deeply. When the session lets a model be chosen for subagents, give them its strongest reasoning model; otherwise use the session's default.
- **Evidence first**: Always cite where information was found (changelog URL, package registry page, GitHub release, etc.)
- **Ask when unsure**: If ambiguity exists (e.g., unclear if a breaking change affects this project), stop and ask rather than guessing silently.
- **Report only**: no merging, closing, commenting, labeling, or `@dependabot` commands. Produce a report; the human decides what to merge.
- **Mark confidence levels**: Every claim about compatibility or safety must be tagged Confirmed/Likely/Speculative.

## Additional Resources

- **`references/research-guide.md`** — Where to find changelogs, security advisories, compatibility information, and effective search strategies for dependency research
- **`references/grouped-prs.md`** — Package inventory, hold-back search, research coverage, and report format for grouped PRs
