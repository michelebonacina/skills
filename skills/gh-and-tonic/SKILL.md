---
name: gh-and-tonic
description: Interact with GitHub repositories using the GitHub CLI (gh) — create/view/merge pull requests, manage issues, check CI run status, cut releases, and inspect repo state. Use when the user asks to push a change to a PR, open an issue, check CI status, create a release, or any other GitHub-hosted operation beyond plain local git. Handles missing or unauthenticated gh installations gracefully.
version: 0.1.0
---

# GitHub CLI

## Overview

This skill provides instructions for operating on GitHub repositories via the `gh` CLI. It covers precondition checks, common operations, and safety rules for destructive or public-facing actions.

It is **on-demand**: load it when a task involves GitHub (PRs, issues, releases, CI, code review), not automatically on every code change. Local-only git work needs no more than plain `git`.

## Step 0 — Preconditions (run before anything else)

Check, in order, and stop with guidance if a check fails:

1. **Installed?** `gh --version`
   - If missing, tell the user how to install (do not install silently):
     - Windows: `winget install GitHub.cli`
     - macOS: `brew install gh`
     - Debian/Ubuntu: see https://github.com/cli/cli#installation
2. **Authenticated?** `gh auth status`
   - If not logged in, prompt the user to run `gh auth login` themselves (interactive; do not attempt to automate credential entry).
3. **Is this a GitHub repo?** `git remote -v`
   - If no remote, or the remote is not GitHub (e.g. GitLab, Gitea, Bitbucket), say so and stop. Do not attempt workarounds against non-Git hosts.
4. **Repo slug.** Derive `OWNER/REPO` from the remote URL. If ambiguous (multiple remotes), ask the user which to target.

## Core Principles

- **Never destroy or publish without confirmation.** Force-pushes, merges, PR/issue creation, releases, and repo visibility changes all require the user's explicit go-ahead in the current conversation.
- **Read freely, write carefully.** Listing, viewing, and status checks are safe to run unprompted; anything that changes remote state is not.
- **Prefer scoped commands.** Use `--repo OWNER/REPO` or run from inside the repo; avoid relying on ambient defaults when scripting multiple calls.
- **Surface failures, don't retry blindly.** If `gh` returns an auth, permission, or rate-limit error, report it verbatim and suggest the fix.

## Common Operations

### Pull requests

```bash
gh pr create --title "..." --body "..." [--base BRANCH] [--draft]
gh pr list [--state open] [--author @me]
gh pr view [NUMBER | BRANCH] [--web]
gh pr checks [NUMBER]            # CI status for a PR
gh pr diff [NUMBER]
gh pr merge [NUMBER] [--squash|--merge|--rebase]   # requires confirmation
gh pr checkout [NUMBER]
```

- When creating a PR, draft the title/body from the actual diff (`git log`, `git diff` against the base branch) — do not invent content.
- Follow the repo's commit/PR conventions if detectable (e.g. Conventional Commits).
- Never `--force` push to a PR branch without asking.

### Issues

```bash
gh issue list [--state open] [--label LABEL]
gh issue view NUMBER
gh issue create --title "..." --body "..." [--label ...]
gh issue comment NUMBER --body "..."
gh issue close NUMBER
```

### CI / Actions

```bash
gh run list [--branch BRANCH] [--limit 5]
gh run view [RUN-ID]             # includes failed step details
gh run watch [RUN-ID]            # poll until finished
gh run view [RUN-ID] --log-failed
```

- After a push, it is reasonable to check `gh run list` once; report failures with the failing step name and a short log excerpt.

### Releases and tags

```bash
gh release list
gh release create TAG [--title "..." --notes "..."] [--draft] [--prerelease]
```

- Default to `--draft` unless the user explicitly asks to publish immediately.
- Generate notes from merged PRs/commits since the previous tag when the user doesn't supply them.

### Repository inspection

```bash
gh repo view [--web]
gh api repos/OWNER/REPO          # fallback for anything without a dedicated subcommand
```

## Safety Rules (hard requirements)

1. **Confirm before creating anything public**: PRs, issues, comments, releases, discussions.
2. **Confirm before any merge, delete, close, or force-push** — including `gh pr merge`, `gh release delete`, `git push --force` to a GitHub remote.
3. **Never paste secrets** into PR bodies, issue comments, or release notes. If a diff contains what looks like a credential, redact it before using it in any GitHub payload.
4. **Respect repo conventions**: check `CONTRIBUTING.md` and PR templates (`.github/PULL_REQUEST_TEMPLATE.md`) before opening a PR; use the template if present.
5. **Don't switch accounts or scopes** without the user asking: no `gh auth login`, `gh auth switch`, or `gh auth refresh` on your own initiative.

## Graceful Degradation

- `gh` missing → report the install command for the detected OS; continue with any local-only parts of the task.
- Not authenticated → report `gh auth status` output; ask the user to log in; do not loop retrying.
- Non-GitHub remote → state which host was detected and offer the equivalent local `git` operations instead.
- Rate limited / network error → show the error, suggest retrying later; do not hammer the API.

## Interaction with Other Skills

- If the user asks to "commit and open a PR", the local commit-message work may follow the `auto-dev-workflow` conventions, but **this skill owns the GitHub-facing steps** (push, PR creation, CI checks).
- This skill does not modify files or docs; it only operates on repository state.
