---
name: doc-scaffold
description: Scaffold project documentation files (README.md, CHANGELOG.md, CONTRIBUTING.md, docs/, etc.) without creating any source code or language-specific configuration. Suitable for brand-new projects or existing repos that lack documentation.
version: 0.2.0
---

# Doc Scaffold

## Overview

Generate a complete, project-agnostic documentation skeleton. This skill never creates source code, build configs, or language-specific files — only markdown documentation and supporting folders.

Users may invoke this at **project initialization** (empty repo) or **retroactively** (mature repo with missing docs). The skill detects existing files interactively and offers to skip, overwrite, merge, or refactor them.

**Out of scope:** `AGENTS.md` and any agent-specific instruction files. Those belong to the `agent-init` skill.

## Trigger examples

- "Scaffold docs for this project."
- "Set up documentation files."
- "This repo has no README — create one along with the standard docs."
- "Bootstrap a docs/ folder for the existing project."

## What the skill creates

### Minimal
- `README.md`

### Basic
- `README.md`
- `CHANGELOG.md`

### Extended
- `README.md`
- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `LICENSE` (template placeholder with common options: MIT, Apache-2.0, GPL-3.0)
- `docs/`
  - `DESIGN.md` (architecture & decisions)
  - `ROADMAP.md` (milestones & planned work)
  - `API.md` (public interface documentation)
- `.github/`
  - `PULL_REQUEST_TEMPLATE.md`
  - `ISSUE_TEMPLATE/bug_report.md`
  - `ISSUE_TEMPLATE/feature_request.md`

### Custom
User picks a la carte from the extended list.

## Workflow

### Step 1 — Assess current state

Inspect the repo root and common doc locations to discover what already exists.

Checklist:
- `README.md`
- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `LICENSE`
- `docs/` and its contents
- `.github/` and its contents
- Any other `.md` files that might be doc-related

Present findings in a concise list:
```
Existing docs detected:
✓ README.md
✗ CHANGELOG.md
✗ docs/
```

### Step 2 — Choose scope

Ask the user to select a level. If the repo is entirely empty, default to **Basic** but still confirm.

```
Select documentation level:
[m] Minimal — README.md only
[b] Basic — README.md + CHANGELOG.md (default)
[e] Extended — Basic + CONTRIBUTING, CODE_OF_CONDUCT, LICENSE, docs/, .github/
[c] Custom — pick individual files
[x] Cancel
```

### Step 3 — Resolve conflicts interactively

For every file that would be created but already exists, present options:

```
README.md already exists (324 lines).

[s] Skip — leave the existing file untouched
[o] Overwrite — replace with the scaffold template
[m] Merge — append scaffold sections that are missing (e.g., add Install & Usage if they don't exist)
[r] Refactor — reorganize existing content into the scaffold structure (e.g., move long API docs into docs/API.md)
[b] Backup — rename existing to README.md.bak, then write scaffold
```

Default to **Skip** unless the user explicitly chooses otherwise.

For the `docs/` and `.github/` folders, create the folder structure even if individual files inside are skipped.

### Step 4 — Generate content

Each file is populated with **project-agnostic placeholder sections** and inline instructions for the user to fill in. No hardcoded technology or language references.

**README.md** sections:
- Title & one-line description
- Table of Contents (optional, auto-inserted for Extended)
- Installation / Setup (placeholder)
- Usage (placeholder)
- Features (placeholder)
- Contributing (link to CONTRIBUTING.md if Extended)
- License (link to LICENSE if Extended)

**CHANGELOG.md**:
- Keep a Changelog format header and `[Unreleased]` section.
- Empty `### Added`, `### Changed`, `### Fixed` subsections.

**CONTRIBUTING.md**:
- How to file issues
- How to submit changes (branch naming, commit style placeholder)
- Development setup placeholder
- Code of conduct reference

**CODE_OF_CONDUCT.md**:
- Standard Contributor Covenant template (or simple custom pledge)
- Enforcement contact placeholder

**LICENSE**:
- Full text of the chosen license (MIT / Apache-2.0 / GPL-3.0 / Other)
- Copyright year and holder placeholders

**docs/DESIGN.md**:
- Architecture overview placeholder
- Key decisions (ADR-style)
- Data flow / diagram placeholder

**docs/ROADMAP.md**:
- Short-term / mid-term / long-term sections
- Completed marker syntax

**docs/API.md**:
- Endpoint / function / interface placeholder table
- Auth / error convention placeholders

**.github/PULL_REQUEST_TEMPLATE.md**:
- Description
- Type of change (checkboxes)
- Checklist (tests, docs, lint)

**.github/ISSUE_TEMPLATE/bug_report.md**:
- Environment
- Steps to reproduce
- Expected vs actual behavior

**.github/ISSUE_TEMPLATE/feature_request.md**:
- Problem statement
- Proposed solution
- Alternatives considered

### Step 5 — Report and next steps

Present a summary of what was created, skipped, backed up, or merged:

```
Created:
  README.md (merged with existing)
  CHANGELOG.md
  docs/
    DESIGN.md
    ROADMAP.md

Skipped (already existed):
  CONTRIBUTING.md

Next steps:
- Fill in placeholder sections marked with <!-- TODO -->.
- Run agent-init if you also need an AGENTS.md for AI agent instructions.
- Once development starts, auto-dev-workflow will keep these docs in sync.
```

## User Interaction Patterns

- **New empty repo** — Walk through scope selection, no conflict resolution needed.
- **Existing repo with partial docs** — Heavier conflict-resolution phase. Always default to safe options (Skip / Backup).
- **Fast mode** (if user previously said "apply automatically") — Skip conflict dialogs; create only missing files, never overwrite.
- **Idempotent re-runs** — Running the skill twice should be safe: it detects existing files and skips them unless the user explicitly opts into overwrite.

## Edge Cases & Safeguards

- **No git repo** — Warn that docs are being created in a plain directory, but proceed if the user confirms.
- **Monorepo** — Ask whether docs should be at root or if specific packages need their own READMEs. Default to root-level scaffold only.
- **Non-empty root** — If source files already exist (e.g., `.py`, `.js`, `.rs`), infer project name from folder or existing package metadata, but do not create language-specific configs.
- **Highly customized existing README** — The "Refactor" option should split oversized sections into `docs/` rather than destroying them.
- **AGENTS.md missing** — Note it in the summary, but do not generate it. Suggest using the `agent-init` skill.

## Cross-project Portability Notes

- No assumptions about language, framework, runtime, or package manager.
- No `package.json`, `Cargo.toml`, `pyproject.toml`, or other tech-specific files are ever touched or created.
- Placeholder text should be generic enough for software, hardware, research, or creative projects.
- Folder names (`docs/`, `.github/`) follow widely adopted conventions; do not invent project-specific alternatives.
