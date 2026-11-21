---
name: gl-and-tonic
description: Interacts with GitLab repositories using the GitLab CLI (glab) to create, view, and merge merge requests, manage issues, check CI pipelines, create releases, and inspect project state. Use for GitLab-hosted operations beyond plain local git, including pushing a branch for a merge request. Handles missing or unauthenticated glab installations gracefully.
version: 0.1.0
---

# gl-and-tonic

## Overview

This skill provides instructions for operating on GitLab repositories via the `glab` CLI. It covers precondition checks, common operations, and safety rules for destructive or public-facing actions.

It is **on-demand**: load it when a task involves GitLab (merge requests, issues, CI, releases, code review), not automatically on every code change. Local-only git work needs no more than plain `git`.

## Step 0 — Preconditions (run before anything else)

Check, in order, and stop with guidance if a check fails:

1. **Installed?** `glab --version`
   - If missing, tell the user how to install (do not install silently):
     - macOS: `brew install glab`
     - Windows and Debian/Ubuntu: see the [official installation instructions](https://gitlab.com/gitlab-org/cli#installation) and [release downloads](https://gitlab.com/gitlab-org/cli/-/releases).
2. **Is this a GitLab project?** `git remote -v`
   - Accept GitLab.com, GitLab Self-Managed, and GitLab Dedicated. If a custom host is unfamiliar, ask the user to confirm it is GitLab. If no remote exists or the target is not GitLab, stop and offer local `git` alternatives.
3. **Which project?** Derive the hostname and full namespace/project path from the remote URL, preserving all subgroup segments and dropping the `.git` suffix. If the target is ambiguous (including forks), ask the user which project to target.
4. **Authenticated on that host?** `glab auth status --hostname HOST`
   - If not logged in, ask the user to run `glab auth login --hostname HOST` interactively. Do not automate credential entry or show tokens.

## Core Principles

- **Never destroy or publish without confirmation.** Force-pushes, merges (including auto-merge), merge request or issue creation, release creation, and visibility changes require the user's explicit go-ahead in the current conversation.
- **Read freely, write carefully.** Listing, viewing, and status checks are safe to run unprompted. Before a push, confirm the remote and branch to update.
- **Prefer scoped commands.** Run from the intended repository or pass `--repo https://HOST/GROUP/SUBGROUP/PROJECT` where supported. `repo view` takes the project URL as a positional argument; `api` uses `--hostname` and an explicit project ID or encoded path when targeting a project outside the current context.
- **Surface failures, don't retry blindly.** Report auth, permission, and rate-limit errors with any secrets redacted, then suggest the fix.

## Common Operations

### Merge requests

```bash
glab mr create --title "..." --description "..." [--target-branch BRANCH] [--draft]
glab mr list [--author USERNAME]            # Open merge requests by default
glab mr view [MR_IID | BRANCH] [--web]
glab ci get --merge-request MR_IID --with-job-details
glab mr diff [MR_IID | BRANCH]
glab mr merge MR_IID --auto-merge=false [--squash]  # Requires confirmation
glab mr checkout [MR_IID | BRANCH]
```

- When creating a merge request, draft the title/body from the actual diff (`git log`, `git diff` against the base branch) — do not invent content.
- Use the project-local merge request number (`!42` means IID `42`), not its global API ID.
- Follow the repo's commit and merge request conventions. Push the source branch only as requested; avoid `glab mr create --fill` unless its implicit push is intended, or disable it with `--push=false`. For a fork, scope the command to the confirmed target project and specify the source fork with `--head`.
- The project controls its merge method. Use `--squash` when requested and permitted. `--rebase` rebases the source commits onto the target branch; it does not override the project's merge method. Enable auto-merge only if explicitly confirmed.
- Never `--force` push to a merge request branch without asking.

### Issues

```bash
glab issue list [--label LABEL]             # Open issues by default
glab issue view ISSUE_IID
glab issue create --title "..." --description "..." [--label LABEL]
glab issue note ISSUE_IID --message "..."
glab issue close ISSUE_IID
```

### CI / Pipelines

```bash
glab ci list [--ref BRANCH] --per-page 5
glab ci get --pipeline-id PIPELINE_ID --with-job-details
glab ci status --branch BRANCH --wait     # Wait for the latest pipeline on a branch
glab ci get --pipeline-id PIPELINE_ID --status failed --with-job-details
glab ci trace JOB_ID                     # Read a failed job's log
```

- To watch an exact pipeline ID, poll `glab ci get --pipeline-id PIPELINE_ID --output json` at a reasonable interval with a timeout. Stop when it finishes, or report if it is blocked on a manual job. Do not use the branch-based wait as a substitute when the ID matters.
- After a push, check `glab ci list` once for the branch and pushed commit. Report failures with the job name and a short, redacted log excerpt.

### Releases and tags

```bash
glab release list
glab release create TAG --name "..." --notes "..." --no-update [--ref COMMIT_SHA]
```

- `glab release create` has no GitHub-style `--draft` or `--prerelease` flags. If the user asks for a draft or has not confirmed publication, prepare the notes locally or in the conversation; do not run the create command.
- Before publishing, confirm the tag and its target commit. If the tag does not exist, `glab release create` creates it; specify `--ref COMMIT_SHA` so it does not silently target the default branch. Use `--no-update` to avoid overwriting an existing release.
- Generate notes from merged merge requests and commits since the previous tag when the user doesn't supply them.

## Repository inspection

```bash
glab repo view [PROJECT_URL] [--web]
glab api projects/:fullpath       # Current project's URL-encoded namespace/project path
# Explicit scope, e.g. outside the checkout or with multiple remotes:
glab api --hostname HOST projects/PROJECT_ID
```

## Safety Rules (hard requirements)

1. **Confirm before creating remote content**: merge requests (including drafts), issues, comments, releases, and discussions.
2. **Confirm before any merge, delete, close, or force-push** — including `glab mr merge`, `glab release delete`, and `git push --force` to a GitLab remote.
3. **Never paste secrets** into merge request bodies, issue comments, or release notes. If a diff contains what looks like a credential, redact it before using it in any GitLab payload.
4. **Respect repo conventions**: check `CONTRIBUTING.md` and the project's `.gitlab/merge_request_templates/` or `.gitlab/issue_templates/`. Use the applicable template when present.
5. **Don't change credentials, accounts, or scopes.** Leave interactive login to the user.

## Graceful Degradation

- `glab` missing → provide installation guidance for the detected OS; continue with any local-only parts of the task.
- Not authenticated → report the redacted `glab auth status --hostname HOST` result, ask the user to log in, and stop retrying.
- Command or flag unavailable in the installed version → check `glab <command> --help` and use a documented read-only alternative where appropriate, such as the merge request pipelines API (`GET projects/:id/merge_requests/:iid/pipelines`). Do not guess at syntax.
- Non-GitLab remote → state which host was detected and offer the equivalent local `git` operations instead.
- Rate limited / network error → show the error, suggest retrying later; do not hammer the API.

## Interaction with Other Skills

- If the user asks to "commit and open a merge request", the local commit-message work may follow the `diff-and-dish` conventions, but **this skill owns the GitLab-facing steps** (push, merge request creation, CI checks).
- This skill does not author or edit project files or docs; commands like `glab mr checkout` do change the local working tree.
