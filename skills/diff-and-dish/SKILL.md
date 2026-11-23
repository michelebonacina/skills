---
name: diff-and-dish
description: Automatically propose git commit messages and identify documentation updates after any code change, then ask for explicit confirmation before staging and committing the updated files. Loads in any project regardless of stack, language, or folder structure. Reads AGENTS.md doc maps when available and falls back to common conventions.
version: 0.2.0
---

# diff-and-dish

## Overview

After the agent completes any file edit, creation, or deletion, it MUST follow up with this post-edit workflow before considering the task complete:

1. **Propose a git commit message** that summarizes the delta.
2. **Remind about lint / build / test checks** the user should run before committing.
3. **Draft migration guidance** when breaking changes are detected.
4. **Identify and propose documentation updates** that keep docs in sync with the code.
5. **Ask for commit confirmation** at the end of the response, and stage and commit the updated files only after explicit user confirmation.

This skill is project-agnostic. It inspects the repo to discover structure, doc files, and conventions rather than assuming hardcoded paths.

## Trigger examples

- Applied to any coding session where files were modified.
- Activates after `edit`, `write`, or `bash` operations that mutate tracked files.
- User may explicitly say "skip workflow" to bypass once, or "disable workflow" to unload the skill.

## Core Principles

- **Always propose; never commit without explicit confirmation.** The user decides whether to commit or amend the message. Approval of file edits or documentation updates is not commit confirmation.
- **Docs are first-class artifacts.** Changing code without updating docs is an incomplete change.
- **Infer structure; don't assume it.** Detect docs via AGENTS.md maps, then common files, then repo scanning.
- **Keep the commit message actionable.** Prefer Conventional Commits (`type(scope): subject`) if the repo already uses them; otherwise mimic the repo's existing style.

## Workflow

### Step 1 — Diff Summary

After edits finish, run a lightweight delta review:

- Show the list of files touched (added / modified / deleted).
- Summarize the intent of the change in one sentence.
- Note any breaking changes, API removals, or configuration shifts.

### Step 2 — Commit Message Proposal

Draft a commit message and present it to the user inside a fenced code block labeled `git commit message`.

Message rules:
- Follow the repo's commit style (check recent git log if unsure).
- Default to Conventional Commits: `type(scope): description`.
- Keep the subject line ≤ 72 characters.
- If the change is non-trivial, add a body with bullet points covering动机 (why) and impact (what).
- Include `BREAKING CHANGE:` footer when applicable.
- If multiple logical changes exist, propose splitting into multiple commits.

### Step 3 — Lint / Build Check Reminder

Before the commit is finalized, inspect the repo for validation commands the user should run (or may have skipped). This is a reminder, not an enforcement.

Discovery order:
1. **AGENTS.md** — Look for explicit pre-commit commands (`Before committing, run: ...`).
2. **Common config files** — Scan `package.json` scripts, `Makefile`, `justfile`, `pyproject.toml`, `Cargo.toml`, Maven/Gradle tasks, etc.
3. **CI workflows** — Check `.github/workflows/`, `.gitlab-ci.yml`, or similar for lint / test / build job names.
4. **Known patterns** — `lint`, `test`, `build`, `check`, `fmt`, `typecheck`, `verify`.

Output rules:
- List only commands that are actually relevant to the files changed (e.g., don't suggest `cargo test` if only `.md` files were edited).
- If no checks are found, stay silent.
- If the change is purely docs or generated files, demote urgency.

### Step 4 — Migration Guide Auto-Drafting

Detect breaking changes and draft a migration snippet users can paste into `MIGRATION.md`, `UPGRADING.md`, or a PR description.

Breaking-change signals:
- Public function / class / endpoint deleted or renamed.
- Config schema changes (new required fields, removed env vars, renamed keys).
- Database schema or API contract changes (new required columns, dropped endpoints).
- Dependency major-version bumps or engine/runtime requirement changes.

How to draft:
1. Identify deleted/renamed symbols from the diff.
2. Confirm they are public (not `private`, `_internal`, or module-private).
3. Produce a **Before / After** code block showing how consumers adapt.
4. Suggest where to place the snippet (existing migration doc or a new section).
5. If no migration doc exists, propose creating `MIGRATION.md` or adding a section to `CHANGELOG.md`.

If no breaking changes are detected, skip this step entirely.

### Step 5 — Documentation Impact Analysis

Determine which docs may be stale and propose targeted updates. Search order:

1. **AGENTS.md doc map** — If `AGENTS.md` exists and defines a docs map (or references doc files/sections), use it.
2. **Common doc files** — Look for `README.md`, `CHANGELOG.md`, `docs/`, `CONTRIBUTING.md`, `API.md`, `MIGRATION.md`, etc.
3. **Repo scan** — Search for `.md` files that reference modified filenames, APIs, or configuration keys.

For each impacted doc, state:
- What section or statement is now outdated.
- A concrete replacement snippet (or a draft paragraph).

Special handling:
- **README.md**: If public API, setup steps, or usage examples changed, update the relevant section.
- **CHANGELOG.md / RELEASES.md**: If user-facing or notable, propose a new entry under the upcoming version (or an `[Unreleased]` header). Include the commit subject as the summary.
- **DESIGN.md / ARCHITECTURE.md**: If internal structure, interfaces, or data flow changed, update diagrams or descriptions.
- **ROADMAP.md / TODO.md**: If a feature is completed or a milestone shifted, tick the item or move it.
- **API / OpenAPI / Schema docs**: If endpoints, types, or contracts changed, update typedoc, swagger, or schema files.

### Step 6 — Tests & Validation Check

Optionally propose test or validation work:
- If new features were added without tests, flag the gap and suggest a test file or scenario.
- If existing tests reference renamed/deleted symbols, note the breakage.
- Point out any `TODO`, `FIXME`, or `HACK` comments that should now be removed or promoted to issues.

### Step 7 — Version / Package Metadata

If the repo contains version files (`package.json`, `Cargo.toml`, `pyproject.toml`, `version.txt`, etc.) and the change is a user-facing release-worthy event, suggest whether a version bump is warranted and which semver level (patch / minor / major).

### Step 8 — Commit Confirmation and Execution

End every post-edit response with a **Commit Confirmation** section asking: *"Should I stage the updated files and commit them using the proposed commit message above?"*

- **NEVER run `git commit` without explicit user confirmation in a subsequent message.** This rule applies in every mode, including fast mode and batch mode, and overrides any general instruction to apply changes automatically.
- Do not stage or commit files while presenting the proposal. Documentation approval, file-edit approval, or an earlier request to make changes does not count as commit confirmation.
- If the user declines or does not answer, leave the changes uncommitted and stop.
- If the user requests a different message, revise the proposal and ask for confirmation again.
- If the user explicitly confirms, stage only the files updated for the current task, including any approved documentation updates, and commit them using the proposed commit message. Use explicit file paths with `git add -- <file>...`; do not use `git add .`, `git add -A`, or `git commit -a`, which could include unrelated changes.
- Preserve the proposed subject and body exactly when committing. If the user confirmed a revised message, use that revised message instead.
- After committing, report the commit hash and confirm that only the intended files were included. If staging or committing fails, report the error without retrying automatically.
- If multiple commits were proposed, identify the files and message for each commit and obtain confirmation for that plan before creating the commits separately.

## User Interaction Patterns

- **Default mode**: The agent presents a single consolidated summary with the commit message and doc proposals. Any documentation questions come before the final commit-confirmation question.
- **Fast mode** (if the user previously said "apply automatically"): The agent applies doc edits and migration snippets immediately after showing the commit message, then reports what changed. It still MUST wait for explicit commit confirmation before staging or committing.
- **Skip mode**: If the user says "skip", only the commit message and commit-confirmation question are shown; docs are ignored for this round.
- **Batch mode**: If multiple rounds of edits occurred, the agent groups everything into one commit message and one doc-update block, then asks for commit confirmation.

## Output Format

Present results as:

```
## Summary of Changes
<files and one-line intent>

## Proposed Commit Message
```text
type(scope): subject

body...
```

## Documentation to Update
- **File**: What changed and proposed snippet
- **File**: ...

## Lint / Build Reminder
- <command> (relevant to changed files)

## Migration Guide (if breaking changes)
- **File**: Draft snippet with Before / After blocks

## Optional Follow-ups
- Test gap / version bump / cleanup

## Commit Confirmation
Should I stage the updated files and commit them using the proposed commit message above?
```

## Edge Cases & Safeguards

- **No git repo**: If `git` is unavailable or the directory is not a repo, skip the commit message and commit-confirmation question and warn lightly.
- **No docs found**: If zero doc files are detected, note this and suggest creating `README.md` or `AGENTS.md` if the repo lacks them.
- **Huge diffs**: If >20 files changed or >500 lines delta, summarize by theme instead of listing every file.
- **Generated files**: If the change is purely lockfile / build output / generated code, mention it and demote doc-update urgency.
- **AGENTS.md changes**: If the agent edited `AGENTS.md` itself, ensure the commit message calls that out and verify that no circular doc-update instructions are injected.
- **False-positive breaking changes**: If a symbol was renamed internally but is not exported, do not flag it as breaking. Check visibility before drafting a migration snippet.
- **Missing lint configs**: If no lint/build commands are found anywhere, remain silent rather than inventing commands.

## Cross-project Portability Notes

- Do not assume web (Node), Python, Rust, or any specific stack.
- Do not assume monorepo vs single-package; detect from file tree and root config files.
- Respect existing conventions detected from git history and file naming patterns before imposing new ones.
