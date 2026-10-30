# pi-adds

A collection of portable [pi coding agent](https://github.com/earendil-works/pi-coding-agent) skills and utilities.

**Current release:** v0.2.0

Each skill lives in its own folder under `skills/` and can be copied into your global pi skills directory (`~/.agents/skills/`) to make it available across all your projects.

## Skills

| Skill | Description |
|---|---|
| [`auto-dev-workflow`](skills/auto-dev-workflow/SKILL.md) | Automatically proposes git commit messages, reminds about lint/build checks, drafts migration guides for breaking changes, and identifies documentation updates after any code change. Works in any project regardless of stack, language, or folder structure. |
| [`doc-scaffold`](skills/doc-scaffold/SKILL.md) | Scaffolds project documentation files (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/`, `.github/` templates, and more) without creating any source code or language-specific configuration. Supports interactive conflict resolution on existing files. |
| [`github-cli`](skills/github-cli/SKILL.md) | Interact with GitHub repositories via the `gh` CLI — create/view/merge pull requests, manage issues, check CI run status, cut releases, and inspect repo state. Use for GitHub-hosted operations beyond plain local git. Handles missing or unauthenticated `gh` installations gracefully. |

## Usage

1. Copy the skill folder(s) you want into your global pi skills directory:
   ```bash
# Usage: copy one or more skills into your global skills directory
cp -r skills/auto-dev-workflow ~/.agents/skills/
cp -r skills/doc-scaffold ~/.agents/skills/
```
2. Load the skill(s) in your pi session (or configure pi to load them by default).
3. Use each skill according to your workflow phase.

## Contributing

New skills should follow the structure:

```
skills/<skill-name>/
  SKILL.md       # Required: skill definition with front-matter name + description
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
