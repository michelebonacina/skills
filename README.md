# pi-adds

A collection of portable [pi coding agent](https://github.com/earendil-works/pi-coding-agent) skills and utilities.

**Current release:** v0.1.0

Each skill lives in its own folder under `skills/` and can be copied into your global pi skills directory (`~/.agents/skills/`) to make it available across all your projects.

## Skills

| Skill | Description |
|---|---|
| [`auto-dev-workflow`](skills/auto-dev-workflow/SKILL.md) | Automatically proposes git commit messages, reminds about lint/build checks, drafts migration guides for breaking changes, and identifies documentation updates after any code change. Works in any project regardless of stack, language, or folder structure. |

## Usage

1. Copy the skill folder(s) you want into your global pi skills directory:
   ```bash
   cp -r skills/auto-dev-workflow ~/.agents/skills/
   ```
2. Load the skill in your pi session (or configure pi to load it by default).
3. After any file edit, the agent will propose a commit message, remind you about pre-commit checks, flag any breaking changes with migration snippets, and identify docs that need updating.

## Contributing

New skills should follow the structure:

```
skills/<skill-name>/
  SKILL.md       # Required: skill definition with front-matter name + description
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
