# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **`brick-it` skill** — Guides exploratory work with a coarse blueprint, one verifiable brick at a time, and evidence-based replanning without a detailed plan up front.

- **`tube-and-tell` skill** — Retrieves existing YouTube captions for transcripts, timestamped excerpts, and caption-based analysis, with language selection, a `yt-dlp` fallback, and clear access and accuracy limits.

- **`train-on-the-job` skill** — Tutors learners while building real projects in small, explained steps, with optional persistent progress notes and an opt-in project instruction for resuming training across sessions. Includes four working modes, from agent demonstration to independent design and review, and tracks evidence of learner competence separately from project verification.

- **`gl-and-tonic` skill** — Covers GitLab merge requests, issues, CI pipelines, releases, and project inspection via `glab`, with support for self-managed hosts and confirmation before publishing or destructive actions.

### Changed
- **`diff-and-dish` v0.4.0** — Requires a direct, single-use request before staging or committing.
- **`diff-and-dish` v0.3.0** — Requires explicit approval before applying proposed documentation updates, including changelog and migration notes, and asks separately before staging and committing. Removed automatic application of proposed documentation edits.
- **`diff-and-dish` v0.2.0** — Now ends each post-edit response by asking for explicit confirmation to stage and commit the updated files with the proposed commit message. Commits are never created without confirmation, and only intended files are staged after approval.
- Replaced the root README's skills table with linked skill headings and moved usage instructions and examples into per-skill READMEs. Installation and management commands remain in the root README.

### Fixed
- **`diff-and-dish` v0.3.1** — Carries forward relevant commit-message and documentation proposals across edit rounds in the same session, reconciles them with the current changes, and asks for fresh approval of revised proposals.
- Aligned all `SKILL.md` titles with their current skill names.

## [0.4.0] - 2026-11-20

- Documented commands to list, check, update, and remove installed skills.

- Updated installation instructions to use `npx skills@latest add michelebonacina/skills` and made current documentation agent-neutral.

- Renamed the `feature-plan` skill to `the-feature-heist`.

- Renamed the `auto-dev-workflow` skill to `diff-and-dish`.

- Renamed the `github-cli` skill to `gh-and-tonic`.

- Renamed the `doc-scaffold` skill to `doc-me-up`.

## [0.3.0] - 2026-11-06

### Added
- **`feature-plan` skill** — A new portable pi skill that turns a one-sentence feature seed into a detailed implementation plan written to `.plans/<yyyymmdd-hhmm>-<slug>.md`. Requirements are elicited through a code-aware interview: the agent inspects the repo first, then asks rounds of at most four broad → specific questions, each with a proposed default, and reads the agreed scope back before authoring. The plan records the seed, a decision table (user answer / accepted default / code finding), out-of-scope items, and sequential steps — each with an intent, per-file changes, before/after code snippets, an acceptance check, a proposed commit message, and a rollback note (one commit per step). Can also execute one step at a time, updating the plan as it goes.
- **`github-cli` skill** — A new portable pi skill for interacting with GitHub repositories via the `gh` CLI. Covers creating/viewing/merging pull requests, managing issues, checking CI run status, cutting releases, and inspecting repo state. Use when the user asks to push a change to a PR, open an issue, check CI status, create a release, or any other GitHub-hosted operation beyond plain local git. Handles missing or unauthenticated `gh` installations gracefully.
- README usage instructions and example prompts for each skill, including project-level opt-in and opt-out guidance for `auto-dev-workflow` and common `github-cli` workflows.

## [0.2.0] - 2026-10-14

### Added
- **`doc-scaffold` skill** — A new portable pi skill for project documentation scaffolding. Available in four modes (minimal, basic, extended, custom) that generate `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `docs/`, and `.github/` templates. Works on both brand-new and existing projects, with interactive conflict resolution (skip, overwrite, merge, refactor, backup). Creates only documentation files — no source code or language-specific configuration.

## [0.1.0] - 2026-10-14

### Changed
- **Enhanced `auto-dev-workflow` skill** with two new automated post-edit steps:
  - **Lint / Build Check Reminder** — Automatically discovers and suggests relevant validation commands (from `AGENTS.md`, `package.json`, `Makefile`, CI workflows, etc.) to run before committing.
  - **Migration Guide Auto-Drafting** — Detects breaking changes in public APIs, config schemas, or dependencies and drafts Before/After migration snippets for `MIGRATION.md` or `CHANGELOG.md`.

### Added
- **`auto-dev-workflow` skill** — A new portable pi skill that automates post-edit workflows:
  - Automatically proposes a git commit message after any file change, inferring the repo's commit style or defaulting to Conventional Commits.
  - Identifies documentation that may be stale by reading `AGENTS.md` doc maps, then falling back to common files (`README.md`, `CHANGELOG.md`, `docs/`, etc.).
  - Provides concrete replacement snippets for outdated doc sections rather than vague "update docs" reminders.
  - Flags missing tests, suggests semver version bumps for release-worthy changes, and handles edge cases (no git repo, missing docs, huge diffs, generated files).
  - Supports three user interaction modes: **default** (propose and ask), **fast** (auto-apply docs), and **skip** (commit message only).
