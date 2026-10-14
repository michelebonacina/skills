# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **`auto-dev-workflow` skill** — A new portable pi skill that automates post-edit workflows:
  - Automatically proposes a git commit message after any file change, inferring the repo's commit style or defaulting to Conventional Commits.
  - Identifies documentation that may be stale by reading `AGENTS.md` doc maps, then falling back to common files (`README.md`, `CHANGELOG.md`, `docs/`, etc.).
  - Provides concrete replacement snippets for outdated doc sections rather than vague "update docs" reminders.
  - Flags missing tests, suggests semver version bumps for release-worthy changes, and handles edge cases (no git repo, missing docs, huge diffs, generated files).
  - Supports three user interaction modes: **default** (propose and ask), **fast** (auto-apply docs), and **skip** (commit message only).
