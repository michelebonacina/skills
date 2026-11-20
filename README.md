# Skills

A collection of portable skills for coding agents.

**Current release:** v0.4.0

Each skill lives in its own folder under `skills/` and can be installed for supported coding agents.

## Skills

| Skill | Description |
|---|---|
| [`diff-and-dish`](skills/diff-and-dish/SKILL.md) | Automatically proposes git commit messages, reminds about lint/build checks, drafts migration guides for breaking changes, and identifies documentation updates after any code change. Works in any project regardless of stack, language, or folder structure. |
| [`doc-me-up`](skills/doc-me-up/SKILL.md) | Scaffolds project documentation files (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/`, `.github/` templates, and more) without creating any source code or language-specific configuration. Supports interactive conflict resolution on existing files. |
| [`gh-and-tonic`](skills/gh-and-tonic/SKILL.md) | Interact with GitHub repositories via the `gh` CLI — create/view/merge pull requests, manage issues, check CI run status, cut releases, and inspect repo state. Use for GitHub-hosted operations beyond plain local git. Handles missing or unauthenticated `gh` installations gracefully. |
| [`the-feature-heist`](skills/the-feature-heist/SKILL.md) | Elicits requirements from a one-sentence seed through a guided, code-aware interview (broad questions first, then specific), then writes a detailed implementation plan into a timestamped markdown file (`.plans/yyyymmdd-hhmm-slug.md`) split into sequential steps with concrete file changes, code snippets, acceptance checks, and one proposed commit per step. Executes one step at a time on request. |
| [`train-on-the-job`](skills/train-on-the-job/SKILL.md) | Tutors a learner in a language, framework, or other technical competence while building a real project in small, explained steps. Supports hands-on learning, incremental implementation, and resuming a project-based training session. |

## Installation

From the project where you want to use the skills, run:

```bash
npx skills@latest add michelebonacina/skills
```

Follow the prompts to select skills and agents. Installation scope and location depend on your selections. Restart or reload your agent if needed.

## Manage installed skills

Run these commands from your project directory:

```bash
# List installed skills
npx skills@latest list

# Check for updates
npx skills@latest check

# Update installed skills
npx skills@latest update

# Remove a skill by name
npx skills@latest remove <skill-name>
```

Replace `<skill-name>` with the skill's name. Add `-g` to any of these commands to target globally installed skills. Without `-g`, `list` and `remove` target project skills; `check` and `update` may prompt for a scope or choose one automatically in non-interactive sessions.

## Using skills

A compatible agent may select a relevant skill automatically, or you can request it by name. The examples below are prompts for your agent, not shell commands.

## diff-and-dish

When available, this skill is intended to run after file edits, creations, or deletions and propose a commit message, relevant checks, and documentation updates. Breaking changes may also produce migration guidance. It never commits automatically.

Your agent may select the skill automatically, but selection is not guaranteed. To request it explicitly for a task:

```text
Use the diff-and-dish skill to review my changes and suggest a commit message.
```

To encourage consistent automatic use in a project, add this instruction to the project's `AGENTS.md` (or your agent's equivalent instructions file):

```markdown
After editing, creating, or deleting files, load the available `diff-and-dish` skill and follow its post-edit workflow, including proposing a commit message. Do not commit unless I ask.
```

To opt out for that project instead, replace the instruction above with:

```markdown
Do not automatically load or follow `diff-and-dish` after file changes, and do not propose a commit message unless I explicitly request one.
```

These are instructions to the agent, not a guaranteed on/off switch. For a one-time exception, ask your agent to skip the workflow or not propose a commit message. To remove the skill from automatic selection, remove all installed copies from the locations your agent discovers, then reload or restart the agent if needed.

## doc-me-up

Use to create project documentation. Choose minimal, basic, extended, or custom scope when prompted; existing files are skipped by default unless you choose otherwise.

```text
Use the doc-me-up skill to scaffold a README and CHANGELOG for this project.
```

## gh-and-tonic

Use for GitHub pull requests, issues, CI, and releases. It requires `gh` to be installed and authenticated (`gh auth login`) and a GitHub remote. The agent asks for confirmation before public or destructive actions, such as creating an issue or merging a pull request.

Example prompts for your agent:

**Issues**

```text
Use the gh-and-tonic skill to list open issues and show me the details of issue #42.
Use the gh-and-tonic skill to create an issue titled "Login fails" describing the error I reported.
```

**Pull requests and CI**

```text
Use the gh-and-tonic skill to create a draft pull request for my current branch, using the changes to draft its title and description.
Use the gh-and-tonic skill to show me the diff and CI status for pull request #42.
Use the gh-and-tonic skill to check the latest GitHub Actions runs and explain any failures.
Use the gh-and-tonic skill to merge pull request #42 using squash merge.
```

**Commit and push**

A local commit uses ordinary git; the skill handles the GitHub-facing steps. For example:

```text
Use the gh-and-tonic skill to commit my changes with a suitable message, push the branch, and open a pull request.
```

**Repository and releases**

```text
Use the gh-and-tonic skill to summarize this GitHub repository and list its recent releases.
Use the gh-and-tonic skill to prepare a draft release for v1.0.0 with notes based on changes since the previous release.
```

## the-feature-heist

Use before implementing a large feature. You only need to supply a one-sentence seed — the skill inspects the code, interviews you with a few broad questions round by round (each with a proposed default you can accept), reads back the agreed scope, and then writes the plan to `.plans/<yyyymmdd-hhmm>-<slug>.md` (add `.plans/` to `.gitignore` to keep plans out of commits). Each step is one reviewable commit with its own code snippets, acceptance check, and proposed commit message.

```text
Use the-feature-heist skill to plan adding user invitations to the app.
Use the-feature-heist skill to plan the OAuth login feature — the seed is enough, ask me what you need.
Use the-feature-heist skill to execute step 2 of the newest plan in .plans/.
```

## train-on-the-job

Use to learn a technical skill while building a real project, whether starting from scratch or working in an existing codebase. The agent agrees on a small step, implements it by default, explains and checks it, and then waits for your questions or an explicit request to continue. Choose a working mode, from agent demonstration to independent design and review. The agent tracks what you understand, apply, and demonstrate independently separately from what the project delivers.

```text
Use train-on-the-job to teach me Go while we build the project I need. I'm new to Go; let's start with one small step.
Use train-on-the-job to resume my training, review my progress, and suggest the next step.
```

During setup, the agent offers to keep concise progress and history notes in `.docs/totj/` or another location you choose. It asks for permission to create and routinely update them, and separately before changing Git exclusions. You can choose a local exclusion such as `.git/info/exclude`, or a shared `.gitignore` rule; already tracked files are not made untracked by ignoring them. Ignored notes are neither encrypted nor backed up by Git. If you decline notes, training can continue, but progress may not persist across sessions.

The agent can also propose an opt-in `AGENTS.md` instruction to remind future sessions to load the skill and notes, without authorizing code edits. Review it before accepting: a tracked instruction may affect teammates. The skill must be installed and discoverable, and automatic loading is not guaranteed. Pause, resume, or end training whenever you wish; explicitly invoke the skill if needed.

## Contributing

New skills should follow the structure:

```
skills/<skill-name>/
  SKILL.md       # Required: skill definition with front-matter name + description
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
