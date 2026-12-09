# Grouped Dependabot PRs

A grouped PR bundles many package updates into one PR. Every per-PR subagent step in `SKILL.md` still applies; this file adds what a group needs.

## Package inventory

Take the package list from the diff. Dependabot truncates long PR bodies, so the body can omit packages and release notes. Sort every package into one bucket:

- **Direct runtime**: named in a runtime dependency manifest
- **Dev/tooling**: named only in dev, test, build, or docs dependencies
- **Transitive only**: appears only in the lockfile

Separately, list every **range edit**: a manifest line where Dependabot changed a version range or floor, not just a pin.

## Hold-back search

When the temp-copy resolve fails, find the smallest set of updates to hold back:

1. Read the conflict. Hold back the package it names by restoring its manifest line to the base branch's version, then re-run every resolve from section D step 3. Hold-backs edit the manifest, the resolver's input; the resolver then picks compatible versions for transitive packages.
2. Repeat until every resolve exits 0. A resolver reports one conflict at a time, so expect several rounds.
3. Re-add each held-back package on its own. It stays held back only if a resolve fails without it.

Done when every resolve exits 0 with the hold-back set restored and every other manifest change from the PR kept. Record each round's edit, command, and exit code, and the transitive versions that moved as a result.

## Research coverage

Every package in the group appears in the report's Research coverage list, under exactly one of: changelog read; metadata and advisory check only; not researched, with the reason. Done when the list's count equals the PR's update count.

## Report format

Use this format for a grouped PR. Sections marked "as single-package format" take the same content as their namesakes in `SKILL.md`.

```
## PR #<number>: <title>
**Group**: <group name> | **Updates**: <N> | **Ecosystem**: <ecosystem>, <directories>

### Package inventory
- **Direct runtime (<n>)**: <name old → new>, ...
- **Dev/tooling (<n>)**: <name old → new>, ...
- **Transitive only (<n>)**: <notable ones; the full list is under Research coverage>
- **Range edits**: <manifest line before → after>, ...

### Lockfile sync
<as single-package format>

### CI/CD Status
<as single-package format; name the root cause when several checks fail on it>

### Local checks
- Temp copy: <path>, head <sha>
- Resolve (one line per command): <command> → exit <code>; <each conflict, with the constraint that causes it>
- Lint (one line per command, lint and format-check): <command>; <new version: error or reformat count by rule> vs <old version: count> (or: Not needed — CI ran lint and format-check)

### Hold-back set
| Package | PR version | Hold at | Conflict | Evidence |
|---------|------------|---------|----------|----------|
- Re-resolve with hold-backs (one line per command): <command> → exit 0; transitive versions that moved: <list>
- How to apply: <options, e.g. `@dependabot ignore <package> <minor|patch> version` comment, a dependabot.yml `ignore` entry, or a manual PR with the reduced set>
(or: None — the full group resolves)

### What changed (old → new)
<as single-package format, grouped by package, most significant first>

### Security
<as single-package format>

### Compatibility
<as single-package format>
- Must move together: <packages that only work as a set>

### Codebase impact
<as single-package format>

### Research coverage
- Changelog read (<n>): <packages>
- Metadata and advisory check only (<n>): <packages>
- Not researched (<n>): <package — reason>, ...
- Total: <n> of <N> updates

### Recommendation
**Action**: Merge / Merge with caution / Apply hold-backs, then merge / Hold / Close
**Urgency**: Critical (security) / High / Normal / Low
**Reasoning**: <1-3 sentences>
**Confidence**: <Confirmed / Likely / Speculative — and why>

### Open questions
<each decision the user must make, with the options and their cost>
```
