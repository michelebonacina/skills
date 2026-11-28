# Skills

A collection of portable skills for coding agents.

**Current release:** v0.4.0

Each skill lives in its own folder under `skills/` and can be installed for supported coding agents.

## Skills

A compatible agent may select a relevant skill automatically, or you can request it by name. Open a skill's guide for usage instructions and example prompts.

### [brick-it](skills/brick-it/README.md)

Guides exploratory work with a coarse blueprint, one small verifiable decision or implementation step at a time, and replanning based on evidence rather than a full plan up front.

### [diff-and-dish](skills/diff-and-dish/README.md)

Reviews file changes and proposes a commit message, validation checks, and documentation updates, including migration guidance for breaking changes. Revises proposals across rounds of edits to cover all relevant uncommitted work from the session. Requires explicit approval for documentation edits and a direct request in the current message before staging or committing.

### [doc-me-up](skills/doc-me-up/README.md)

Scaffolds project documentation such as a README, changelog, or contribution guide without adding source code or language-specific configuration.

### [gh-and-tonic](skills/gh-and-tonic/README.md)

Uses `gh` to work with GitHub pull requests, issues, Actions runs, releases, and repository information.

### [gl-and-tonic](skills/gl-and-tonic/README.md)

Uses `glab` to work with GitLab merge requests, issues, CI pipelines, releases, and project information.

### [the-feature-heist](skills/the-feature-heist/README.md)

Turns a one-sentence feature idea into an implementation plan through a guided interview. Each step includes concrete edits, an acceptance check, and a proposed commit message. Executes one step at a time on request.

### [train-on-the-job](skills/train-on-the-job/README.md)

Teaches a technical skill while you build a real project in small, verified steps. Supports different levels of hands-on work and resuming training across sessions.

### [tube-and-tell](skills/tube-and-tell/README.md)

Retrieves existing YouTube captions for transcripts, timestamped excerpts, and analysis of what is said, without claiming to have watched the video.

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

## Contributing

```text
skills/<skill-name>/
  SKILL.md       # Required: skill definition with name, description, and version
  README.md      # Human-facing guide with usage and example prompts
  ...            # Optional: reference files, templates, examples
```

Keep skills project-agnostic. They should inspect the repo to discover conventions rather than assuming hardcoded paths.
