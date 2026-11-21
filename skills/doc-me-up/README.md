# doc-me-up

Scaffolds project documentation for new and existing repositories without adding source code, build tooling, or language-specific configuration.

## Usage

Ask your agent to scaffold documentation and choose a scope when prompted:

- **Minimal:** `README.md` only.
- **Basic:** `README.md` and `CHANGELOG.md`.
- **Extended:** Adds contributor and community files, a license template, a `docs/` folder, and GitHub issue and pull request templates.
- **Custom:** Choose individual documents.

Existing files are skipped by default. For each conflict, you can choose to overwrite, merge, refactor, or back up the existing file first. Review the generated templates and fill in any project-specific placeholders. Agent instruction files such as `AGENTS.md` are out of scope.

## Example prompts

These are prompts for your agent, not shell commands.

```text
Use the doc-me-up skill to scaffold a README and CHANGELOG for this project.
Use doc-me-up to add a CONTRIBUTING.md and a pull request template. Leave existing files unchanged.
```

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
