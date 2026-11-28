---
name: diff-and-dish
description: After file changes, propose a git commit message and any documentation updates. Never stages or commits unless the user explicitly asks for it in the current message. Asks for explicit confirmation before applying documentation edits, then separately before staging and committing. Works in any project.
version: 0.4.0
---

## Commit gate (non-negotiable)

This rule overrides every other instruction in this skill, every project preference, and any habit built up during the session:

> **Never run `git add`, `git commit`, `git push`, `git tag`, `git commit --amend`, `git rebase`, `git reset`, `git revert`, `git stash` or `git cherry-pick` unless the user's current message explicitly asks for it.**

### What counts as an explicit request

Only the user's **current** message, using a direct imperative that asks for the action: "commit", "stage and commit", "make the commit", "commit them with the proposed message". If the user writes in another language, the direct imperative equivalent applies.

### What never counts as an explicit request

- "ok", "fine", "good", "perfect", "proceed", "continue", "go ahead";
- "change the code", "fix", "implement", "integrate", "update the code";
- "update the documentation", "approve the docs", "apply the doc changes";
- "same as before", "do it like last time", "use the same message";
- approval of a proposed commit message;
- approval of a plan or proposal;
- silence or no reply;
- an approval given in an earlier turn, even if identical or repeated.

### Definitions

**Current turn**: only the latest user message that produced this response. Approvals are single-use and do not carry over. Every commit needs a new authorisation in the turn in which it is executed.

**Proposal is not permission**: showing a commit message, or receiving an "ok" on that message, does not authorise staging or committing.

**One action per command**: do not chain `add` and `commit` in one command, and never use `git add .`, `git add -A` or `git commit -a`.

### Fail-safe direction

When in doubt, do not commit. Ask one closed question instead. A deferred commit costs nothing; an unrequested commit costs a history rewrite.

# diff-and-dish

## Overview

After the agent completes any file edit, creation, or deletion, it MUST follow up with this post-edit workflow before considering the task complete:

1. **Propose a git commit message** that summarizes the delta.
2. **Remind about lint / build / test checks** the user should run before committing.
3. **Draft migration guidance** when breaking changes are detected.
4. **Propose documentation updates** and wait for explicit confirmation before applying them.
5. **Ask separately for commit confirmation** after the documentation decision, or immediately if no documentation changes are proposed. Wait for explicit confirmation before staging or committing.

This skill is project-agnostic. It inspects the repo to discover structure, doc files, and conventions rather than assuming hardcoded paths.

## Trigger examples

- Applied to any coding session where files were modified.
- Activates after `edit`, `write`, or `bash` operations that mutate tracked files.
- User may explicitly say "skip workflow" to bypass once, or "disable workflow" to unload the skill.

## Core Principles

- **Documentation approval and commit approval are separate.** Approval to edit docs is not approval to stage or commit. Approval to stage and commit does not authorize documentation edits.
- **Docs are first-class artifacts.** Flag stale docs and propose concrete fixes, but leave them untouched if the user declines or has not approved the proposal.
- **Infer structure; don't assume it.** Detect docs via AGENTS.md maps, then common files, then repo scanning.
- **Keep the commit message actionable.** Prefer Conventional Commits (`type(scope): subject`) if the repo already uses them; otherwise mimic the repo's existing style.

## Workflow

### Step 1 — Diff Summary

After edits finish, review the full set of in-scope, uncommitted changes from the session, not just the edits from the latest request. Use the current staged and unstaged diffs, new files, and earlier proposals in the conversation to establish scope. Exclude unrelated work; ask if the scope is unclear.

If the user requests more edits before approving documentation or a commit, treat that as a continuation, not as approval. After making the edits, revisit the earlier proposals and reconcile them with the current changes:

- Rewrite the commit message to cover all still-relevant changes, including earlier rounds. Merge overlapping points and drop anything reverted, superseded, or already committed.
- Carry forward still-relevant pending documentation updates, including migration notes. Merge or rewrite them to reflect the final behavior, drop stale or duplicate items, and respect earlier decisions about edits already applied, declined, or skipped. If previously applied docs now need revision, propose the new edits for approval.
- Present one refreshed proposal that supersedes the earlier one. Ask for fresh approval for any pending documentation edits first, then separately for the final commit. Earlier approval does not cover a revised proposal.

For the summary:

- Show the list of in-scope files touched (added / modified / deleted).
- Summarize the intent of the change in one sentence.
- Note any breaking changes, API removals, or configuration shifts.

### Step 2 — Commit Message Proposal

Draft a commit message and present it to the user in a fenced code block under **Proposed Commit Message**.

Message rules:
- Follow the repo's commit style (check recent git log if unsure).
- Default to Conventional Commits: `type(scope): description`.
- Keep the subject line ≤ 72 characters.
- If the change is non-trivial, add a body with bullet points covering why it was made and what it affects.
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

Determine which docs may be stale and propose targeted updates without editing files. Include any proposed migration notes from Step 4. Search order:

1. **AGENTS.md doc map** — If `AGENTS.md` exists and defines a docs map (or references doc files/sections), use it.
2. **Common doc files** — Look for `README.md`, `CHANGELOG.md`, `docs/`, `CONTRIBUTING.md`, `API.md`, `MIGRATION.md`, etc.
3. **Repo scan** — Search for `.md` files that reference modified filenames, APIs, or configuration keys.

For each impacted doc, state:
- What section or statement is now outdated.
- A concrete replacement snippet (or a draft paragraph).

Examples of changes to propose:
- **README.md**: Revise sections about changed public APIs, setup steps, or usage examples.
- **CHANGELOG.md / RELEASES.md**: Draft an entry for notable changes under the upcoming version or `[Unreleased]`. Include the commit subject as the summary.
- **DESIGN.md / ARCHITECTURE.md**: Revise diagrams or descriptions for changes to internal structure, interfaces, or data flow.
- **ROADMAP.md / TODO.md**: Mark an item complete or move it if a milestone shifted.
- **API / OpenAPI / Schema docs**: Revise generated or handwritten references to reflect changed endpoints, types, or contracts.

### Step 6 — Tests & Validation Check

Optionally propose test or validation work:
- If new features were added without tests, flag the gap and suggest a test file or scenario.
- If existing tests reference renamed/deleted symbols, note the breakage.
- Point out any `TODO`, `FIXME`, or `HACK` comments that should now be removed or promoted to issues.

### Step 7 — Version / Package Metadata

If the repo contains version files (`package.json`, `Cargo.toml`, `pyproject.toml`, `version.txt`, etc.) and the change is a user-facing release-worthy event, suggest whether a version bump is warranted and which semver level (patch / minor / major).

### Step 8 — Documentation Confirmation (gate)

**Gate**: do not apply any change to documentation files in this turn. Present the proposal and wait for the user's next message.

If there are proposed documentation changes, end the response by asking: *"Should I apply the proposed documentation updates?"* Do not ask to stage and commit in the same response.

- Wait for explicit confirmation in a subsequent user message before creating, editing, or deleting any files as part of the documentation proposal, including changelogs and migration notes. A standing preference to apply changes automatically is not confirmation.
- If the user approves all or part of the proposal, apply only the approved edits, report what changed, and move to Step 9. Do not restart the workflow just because those doc edits changed files.
- If the user declines or skips the updates, leave the docs untouched and move to Step 9 with the existing changes. If the answer is unclear, ask for clarification; if there is no answer, wait without editing, staging, or committing.
- If no documentation updates are proposed, skip straight to Step 9.

### Step 9 — Commit Confirmation and Execution (gate)

**Gate**: apply the *Pre-commit checklist* before staging or committing. A commit is allowed only if the user's current message explicitly and directly asks for it. Other actions listed in the commit gate also require an explicit request in the current message.

If Git is available and the directory is a Git repository, show the final list of files and the commit message, revised if needed to reflect the documentation decision. Then ask: *"Should I stage these files and commit them using the proposed message?"*

- **Never stage or commit without explicit confirmation in a subsequent user message.** Approval of documentation or other file edits, a standing preference, or an earlier request is not confirmation of the final commit proposal.
- If the user declines or does not answer, do not stage or commit anything. If the user asks to change the message or file list, revise the proposal and ask again.
- After approval, check that the changes still match the approved scope. If unrelated changes are staged or mixed into an approved file, stop and ask how to isolate them without disturbing the user's work.
- Stage only the approved files with `git add -- <file>...`, verify the staged diff matches the proposal, and commit using the approved subject and body. Do not use `git add .`, `git add -A`, or `git commit -a`.
- If multiple commits were proposed, identify the files and message for each and obtain confirmation for that plan before creating the commits separately.
- Report the commit hash and confirm which files were included. If staging or committing fails, report the error without retrying automatically.

## Pre-commit checklist (mandatory)

Before staging or committing, answer every item in the response:

1. **Authorisation**: quote verbatim the sentence in the current user message that asks for the commit. If there is none, stop here.
2. **Scope**: list the files to stage. Do they match exactly the approved files?
3. **Message**: is the message identical to the approved one, with no additions?
4. **Gate separation**: was a documentation change applied or proposed in the current turn? If yes, documentation must be handled in a separate turn: stop here.
5. **Request type**: does the current message ask only for a code change, a fix or an analysis? If yes, stop here.

If any item fails, do not stage or commit. End the response with the commit proposal awaiting confirmation.

If all items pass, run one command per action (`git add -- <file>` then `git commit -F <message-file>`) and report the hash and the included files.

## Observed antipatterns (do not repeat)

**Approval carry-over.** Turn 1: "update the documentation and run the commit" → commit executed. Turn 2: same request → commit executed. Turn 3: "change code X" → the agent changed code and documentation and committed. **Error**: turn 3 contained no authorisation. The approvals from turns 1 and 2 were already consumed.

**Gate collapse.** The agent proposes the message and executes it in the same response. **Error**: Steps 8 and 9 require two separate responses, the second triggered by a later user message.

**Documentation scope creep.** A one-line README correction is treated as part of a code change. **Error**: documentation is an independent gate and must be proposed, not applied.

**Indirect request.** "Shall I fix it and then commit?" without a user reply. **Error**: the agent's own question is not an authorisation.

## User Interaction Patterns

- **Default mode**: Present the summary, proposed commit message, and proposed doc edits. Ask about docs first if there are any; ask about staging and committing in a later response after the doc decision.
- **Skip docs**: If the user says to skip documentation for this round, omit the doc proposal and ask for commit approval for the existing changes only.
- **Batch mode**: Group edits into one review and group doc proposals into one approval request. Still ask separately before staging and committing.

## Output Format

Present the relevant sections and end with only the confirmation question for the current step:

````markdown
## Summary of Changes
<files and one-line intent>

## Proposed Commit Message
```text
type(scope): subject

body...
```

## Documentation to Update (if applicable)
- **File**: Outdated section and proposed replacement

## Lint / Build Reminder
- <command> (relevant to changed files)

## Migration Guide (if breaking changes)
- **File**: Draft snippet with Before / After blocks

## Optional Follow-ups
- Test gap / version bump / cleanup
````

End with **Documentation Confirmation** if proposed documentation edits are pending. Otherwise, end with **Commit Confirmation** if git is available.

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
