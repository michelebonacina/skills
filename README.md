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

From the repository root, copy the skill folders you want into your global pi skills directory:

```bash
mkdir -p ~/.agents/skills
cp -r skills/auto-dev-workflow ~/.agents/skills/
cp -r skills/doc-scaffold ~/.agents/skills/
cp -r skills/github-cli ~/.agents/skills/
```

Start pi, or run `/reload` in an existing session. Pi can load a relevant skill automatically when you describe your task; use `/skill:<name>` to explicitly load it. The examples below are prompts to enter in pi, not shell commands.

### auto-dev-workflow

Use after editing files to propose a commit message, relevant checks, and documentation updates. Breaking changes may also produce migration guidance; the skill does not commit automatically.

```text
/skill:auto-dev-workflow Review my changes and suggest a commit message.
```

### doc-scaffold

Use to create project documentation. Choose minimal, basic, extended, or custom scope when prompted; existing files are skipped by default unless you choose otherwise.

```text
/skill:doc-scaffold Scaffold a README and CHANGELOG for this project.
```

### github-cli

Use for GitHub pull requests, issues, CI, and releases. It requires `gh` to be installed and authenticated and a GitHub remote; public or destructive actions require confirmation.

```text
/skill:github-cli Check the CI status for my current pull request.
```

## Contributing

New skills should follow the structure:

```
skills/<skill-name>/
  SKILL.md       # Required: skill definition with front-matter name + description
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
