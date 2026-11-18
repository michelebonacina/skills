# pi-adds

A collection of portable [pi coding agent](https://github.com/earendil-works/pi-coding-agent) skills and utilities.

**Current release:** v0.3.0

Each skill lives in its own folder under `skills/` and can be copied into your global pi skills directory (`~/.agents/skills/`) to make it available across all your projects.

## Skills

| Skill | Description |
|---|---|
| [`diff-and-dish`](skills/diff-and-dish/SKILL.md) | Automatically proposes git commit messages, reminds about lint/build checks, drafts migration guides for breaking changes, and identifies documentation updates after any code change. Works in any project regardless of stack, language, or folder structure. |
| [`doc-me-up`](skills/doc-me-up/SKILL.md) | Scaffolds project documentation files (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/`, `.github/` templates, and more) without creating any source code or language-specific configuration. Supports interactive conflict resolution on existing files. |
| [`gh-and-tonic`](skills/gh-and-tonic/SKILL.md) | Interact with GitHub repositories via the `gh` CLI — create/view/merge pull requests, manage issues, check CI run status, cut releases, and inspect repo state. Use for GitHub-hosted operations beyond plain local git. Handles missing or unauthenticated `gh` installations gracefully. |
| [`the-feature-heist`](skills/the-feature-heist/SKILL.md) | Elicits requirements from a one-sentence seed through a guided, code-aware interview (broad questions first, then specific), then writes a detailed implementation plan into a timestamped markdown file (`.plans/yyyymmdd-hhmm-slug.md`) split into sequential steps with concrete file changes, code snippets, acceptance checks, and one proposed commit per step. Executes one step at a time on request. |

## Usage

From the repository root, copy the skill folders you want into your global pi skills directory:

```bash
mkdir -p ~/.agents/skills
cp -r skills/diff-and-dish ~/.agents/skills/
cp -r skills/doc-me-up ~/.agents/skills/
cp -r skills/gh-and-tonic ~/.agents/skills/
cp -r skills/the-feature-heist ~/.agents/skills/
```

Start pi, or run `/reload` in an existing session. Pi can load a relevant skill automatically when you describe your task; use `/skill:<name>` to explicitly load it. The examples below are prompts to enter in pi, not shell commands.

### diff-and-dish

When available, this skill is intended to run after file edits, creations, or deletions and propose a commit message, relevant checks, and documentation updates. Breaking changes may also produce migration guidance. It never commits automatically.

Pi may select the skill without a manual command, but automatic selection is not guaranteed. To request it explicitly for a task:

```text
/skill:diff-and-dish Review my changes and suggest a commit message.
```

To encourage consistent automatic use in a project, add this instruction to the project's `AGENTS.md`:

```markdown
After editing, creating, or deleting files, load the available `diff-and-dish` skill and follow its post-edit workflow, including proposing a commit message. Do not commit unless I ask.
```

To opt out for that project instead, replace the instruction above with:

```markdown
Do not automatically load or follow `diff-and-dish` after file changes, and do not propose a commit message unless I explicitly request one.
```

These are instructions to the agent, not a guaranteed on/off switch. For a one-time exception, ask pi to skip the workflow or not propose a commit message. To remove the skill from automatic selection altogether, move or remove all installed copies from pi's discovered skill locations and run `/reload` (or restart pi).

### doc-me-up

Use to create project documentation. Choose minimal, basic, extended, or custom scope when prompted; existing files are skipped by default unless you choose otherwise.

```text
/skill:doc-me-up Scaffold a README and CHANGELOG for this project.
```

### gh-and-tonic

Use for GitHub pull requests, issues, CI, and releases. It requires `gh` to be installed and authenticated (`gh auth login`) and a GitHub remote. The agent asks for confirmation before public or destructive actions, such as creating an issue or merging a pull request.

Example prompts to enter in pi:

**Issues**

```text
/skill:gh-and-tonic List open issues and show me the details of issue #42.
/skill:gh-and-tonic Create an issue titled "Login fails" describing the error I reported.
```

**Pull requests and CI**

```text
/skill:gh-and-tonic Create a draft pull request for my current branch, using the changes to draft its title and description.
/skill:gh-and-tonic Show me the diff and CI status for pull request #42.
/skill:gh-and-tonic Check the latest GitHub Actions runs and explain any failures.
/skill:gh-and-tonic Merge pull request #42 using squash merge.
```

**Commit and push**

A local commit uses ordinary git; the skill handles the GitHub-facing steps. For example:

```text
/skill:gh-and-tonic Commit my changes with a suitable message, push the branch, and open a pull request.
```

**Repository and releases**

```text
/skill:gh-and-tonic Summarize this GitHub repository and list its recent releases.
/skill:gh-and-tonic Prepare a draft release for v1.0.0 with notes based on changes since the previous release.
```

### the-feature-heist

Use before implementing a large feature. You only need to supply a one-sentence seed — the skill inspects the code, interviews you with a few broad questions round by round (each with a proposed default you can accept), reads back the agreed scope, and then writes the plan to `.plans/<yyyymmdd-hhmm>-<slug>.md` (add `.plans/` to `.gitignore` to keep plans out of commits). Each step is one reviewable commit with its own code snippets, acceptance check, and proposed commit message.

```text
/skill:the-feature-heist Add user invitations to the app.
/skill:the-feature-heist Plan the OAuth login feature — the seed is enough, ask me what you need.
/skill:the-feature-heist Execute step 2 of the newest plan in .plans/.
```

## Contributing

New skills should follow the structure:

```
skills/<skill-name>/
  SKILL.md       # Required: skill definition with front-matter name + description
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
